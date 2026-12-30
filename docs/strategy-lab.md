# Reproduce the Pi Durable comparisons

[Strategy decisions and results](strategies.md) · [Installation and first probe](probes.md#pi-admission-and-restart) · [Template checks](validation.md#pi-recovery)

These experiments use an actual Pi Durable Harness with synthetic replies. They exercise admission, transcript assembly, scheduling, persistence, validation and recovery. They cannot grade a real model. The code lives in this document so the design can travel without a service, an installed dependency tree or test data from an administrator.

## Run outside the checkout

1. Make an empty disposable directory. Follow the [three-package setup](probes.md#pi-admission-and-restart) in it, using Node 24.18.0. Use the unmodified `index.html` and this chapter from the same handoff. Run as an ordinary user. No API keys or browser sessions are needed. Keep network access off after installation.
2. Review the snippets. In the disposable directory save the Python block below as `extract.py`. Substitute absolute paths for `GUIDE` (this Markdown file) and `INDEX` (the frozen HTML file). Run without Python optimization. The extractor creates four new files and refuses to overwrite existing ones.
3. Run the first three probes, one process at a time. Repeat the timing run after moving to the deployment host. For the optional delegation probe instead extract in a fresh, built `map-reduce` template directory as described [below](#delegation). Its host helper is outside the three npm packages.
4. Capture stdout, versions, exit codes, machine details and any differences. Each top-level invocation makes a new `compare-*` directory. Recovery intentionally terminates its own test subprocesses with code 72. A nonzero **parent** exit means the trial failed. Remove only the disposable files from this run after all processes have closed.

```sh
python extract.py "GUIDE"
node routing.mjs "INDEX"
node timing.mjs "INDEX"
node recovery.mjs "INDEX"
```

```python
from pathlib import Path
import re, sys

guide = Path(sys.argv[1]).read_text(encoding="utf8")
blocks = re.findall(r"^`{3}js\n(.*?)^`{3}$", guide, re.M | re.S)
assert len(blocks) == 7
files = {"routing": [0, 1, 2, 3], "timing": [0, 4],
         "recovery": [0, 5], "delegation": [0, 6]}
for name, parts in files.items():
    with Path(name + ".mjs").open("x", encoding="utf8") as f:
        f.write("\n".join(blocks[i] for i in parts))
```

## Shared setup

The fixture digest guards against accidentally feeding other HTML to the lab. Only five fields from the public review queue and catalog are sent to the faux provider in the routing and timing cases. All jobs in these tests belong to one public partition. No provider requests are made. Compaction and automatic model retries are off to keep comparisons interpretable.

The small `answer` helper assumes exactly one completed turn at a time per conversation, no tools and one text part. A real reader must resolve the settled submission's answer ID and validate all required parts. A newer entry could belong to a different input.

```js
import assert from "node:assert/strict";
import { mkdtempSync, readdirSync, readFileSync, statSync } from "node:fs";
import { join } from "node:path";
import { setTimeout as pause } from "node:timers/promises";
import { createHash } from "node:crypto";
import { BACKGROUND_CONTEXT as ctx } from "@earendil-works/chord/context";
import { createModels, fauxProvider, fauxAssistantMessage } from "@earendil-works/pi-ai";
import { Harness, createRegistry } from "@earendil-works/pi-durable";
import { openNodeSqliteStorage } from "@earendil-works/pi-durable/storage/sqlite/node";
import { openNodeJsonlStorage } from "@earendil-works/pi-durable/storage/jsonl/node";

assert.ok(process.argv.length===3 || ["child","sweep"].includes(process.argv[3]));
globalThis.fetch = async () => { throw Error("offline"); };
const html = readFileSync(process.argv[2], "utf8");
assert.equal(createHash("sha256").update(html).digest("hex"),
  "2e6014746f205dc295ae837170ad3c3b37d61ff497564fcf9fbb69dab695c54c");
const d = JSON.parse(html.split('<script id="snapshot" type="application/json">')[1]
  .split("</script>")[0]);
const byTool = new Map(d.tools.map(t => [t.id, t]));
const rows = d.scan.pending.map(({harness, feature, reason, reviewed}) => ({
  id: harness + "/" + feature, product: harness,
  source: byTool.get(harness).features[feature].source, reason, reviewed
}));
const source = x => x.product + "/" + x.source;
const groups = (items, key) => Object.values(Object.groupBy(items, key));
const work = groups(rows, source);
assert.deepEqual([rows.length, work.length], [36, 27]);
const fake = fauxProvider({tokensPerSecond: Infinity});
const model = {provider: fake.getModel().provider, modelId: fake.getModel().id};
const make = h => h.createConversation({ownership:{kind:"ownerless"}, agent:{model}}, ctx);
const models = createModels();
models.setProvider(fake.provider);
const dir = process.argv[3]==="child" ? undefined : mkdtempSync("./compare-");
async function open(path, type="sqlite") {
  const storage = type === "sqlite" ? await openNodeSqliteStorage(join(path,"pi.db"))
    : await openNodeJsonlStorage(path, ctx, {fsync:true});
  const h = await Harness.open(storage, {models, registry:createRegistry(),
    settings:{retry:{enabled:false},compaction:{enabled:false}}}, ctx);
  h.resume();
  return h;
}
async function send(c, requestId, data) {
  const s = await c.submit({type:"input", requestId, content:JSON.stringify(data)}, ctx);
  const end = await s.wait(ctx);
  assert.equal(end.status,"done");
  return s.id;
}
const label = x => x.id;
const product = x => x.product;
const all = () => "one";
const keys = {all, product, source, label};
const bag = xs => xs.map(label);
const modelCount = () => fake.state.callCount;
const reply = value => fauxAssistantMessage(JSON.stringify(value));
async function answer(c) {
  // One turn at a time per conversation in this lab. Read the newest entry.
  const [e] = (await c.entries({},1,undefined,ctx)).items;
  assert.equal(e.kind,"pi.assistant");
  return JSON.parse(e.model[0].content[0].text);
}
async function trial(run) {
  const h = await open(mkdtempSync(join(dir,"run-")));
  try { await run(h); } finally { await h.close(ctx); }
}
```

## Context and batch boundaries

For the full sensitivity test run `node routing.mjs "INDEX" sweep`. This takes several minutes on the reference machine. The sweep changes which ID is omitted across all 36 positions under each of four policies. Each case starts with a fresh store. Its `sweep` line prints the policy, case count, total rows retried, minimum and maximum. The default command tests a single omission per policy.

The first loop sends one row per call in fixture order. It measures only UTF-8 text in the user and assistant messages passed into each provider call. The next loop sends one request per group, drops one known ID from the first response for its group and retries the whole rejected group one item at a time. Ordered ID equality is the test contract here. This detects duplicates, extra IDs, reordering and omissions. It does not validate meaning. Expected counts refer to this fixture and these exact message bodies.

```js
for (const [name,key] of Object.entries(keys)) await trial(async h=>{
  const threads = new Map();
  let bytes=0, largest=0, mixed=0, foreign=0;
  fake.setResponses(rows.map(()=>({messages})=>{
    const texts=messages.map(m=>m.role==="user" ? m.content : m.content[0].text);
    const size=texts.reduce((sum,s)=>sum+Buffer.byteLength(s),0);
    bytes+=size;
    largest=Math.max(largest,size);
    const turns=messages.filter(m=>m.role==="user").flatMap(m=>JSON.parse(m.content));
    const x=turns.at(-1);
    mixed+=Number(turns.some(y=>source(y)!==source(x)));
    foreign+=Number(turns.some(y=>product(y)!==product(x)));
    return reply([x.id]);
  }));
  for (const x of rows) {
    if (!threads.has(key(x))) threads.set(key(x),await make(h));
    const c=threads.get(key(x));
    await send(c,x.id,[x]);
    assert.deepEqual(await answer(c),[x.id]);
  }
  const counts=[threads.size,bytes,largest,mixed,foreign];
  assert.deepEqual(counts,({all:[1,90651,4863,35,22],product:[5,25856,1897,31,0],
    source:[27,6079,515,0,0],label:[36,4213,129,0,0]})[name]);
  console.log("context",name,threads.size,bytes,largest,mixed,foreign);
});
const worst=work.toSorted((a,b)=>b.length-a.length)[0][0].id;
const omissions=process.argv[3]==="sweep" ? bag(rows) : [worst];
for (const [name,key] of Object.entries(keys)) {
  const repeats=[];
  for (const missing of omissions) await trial(async h=>{
    const before=modelCount();
    let first=0, retried=0;
    const accepted=[];
    const batches=groups(rows,key);
    fake.setResponses(Array(80).fill(({messages})=>{
      const {items,attempt}=JSON.parse(messages.at(-1).content);
      return reply(bag(items).filter(id=>attempt || id!==missing));
    }));
    async function batch(items,attempt) {
      const c=await make(h);
      await send(c,attempt+"/"+items[0].id,{items,attempt});
      const ids=await answer(c);
      if (JSON.stringify(ids)===JSON.stringify(bag(items))) {
        accepted.push(...ids);
        if (!attempt) first+=items.length;
        return;
      }
      assert.equal(attempt,0);
      retried+=items.length;
      for (const x of items) await batch([x],1);
    }
    for (const items of batches) await batch(items,0);
    assert.deepEqual(accepted.sort(),bag(rows).sort());
    assert.equal(retried,batches.find(items=>bag(items).includes(missing)).length);
    assert.equal(modelCount()-before,batches.length+retried);
    repeats.push(retried);
    if (missing===worst) assert.deepEqual([batches.length,first,retried,modelCount()-before],
      ({all:[1,0,36,37],product:[5,22,14,19],source:[27,32,4,31],label:[36,35,1,37]})[name]);
    if (missing===worst) console.log("batch",name,batches.length,first,retried,modelCount()-before);
  });
  if (repeats.length===36) {
    const total=repeats.reduce((n,v)=>n+v,0);
    assert.equal(total,({all:1296,product:352,source:64,label:36})[name]);
    console.log("sweep",name,repeats.length,total,Math.min(...repeats),Math.max(...repeats));
  }
}
```

## Document refresh

The twelve steps describe one public surface. The hand-written expected column is independent of the cache. The parser change deliberately switches the assumed transport. The rule change forces review. The host owns blocked and expired states. Full input equality is sufficient for this structured fixture. In production use the complete versioned evidence key from the [strategy guide](strategies.md#refresh-public-documentation).

```js
// The page is structured test input. The parser revision changes the default transport.
const A={chrome:0, plan:"team", phrase:"invoke", extra:"guide"};
const B={...A,plan:"enterprise"};
const C={...B,phrase:"cannot invoke"};
const trace=[
  [A,1,1,"team/remote/yes"], [A,1,1,"team/remote/yes"],
  [{...A,chrome:1},1,1,"team/remote/yes"], [{...A,extra:"intro"},1,1,"team/remote/yes"],
  [B,1,1,"enterprise/remote/yes"], [C,1,1,"enterprise/remote/no"],
  [null,1,1,"blocked"], [C,1,1,"enterprise/remote/no"], [A,1,1,"team/remote/yes"],
  [A,2,1,"team/local/yes"], [A,2,2,"review"], [null,2,2,"expired"]
];
const strategies={
  every: (p,v,i)=>i,
  page: p=>p,
  versioned: (p,v)=>[p,v],
  literal: p=>p.phrase,
  scoped: (p,v)=>[p.plan,p.phrase,v]
};
for (const [name,key] of Object.entries(strategies)) await trial(async h=>{
  const before=modelCount(), cache=new Map(), errors=[],events=[];
  let last;
  fake.setResponses(trace.map(()=>({messages})=>{
    const {p,v}=JSON.parse(messages.at(-1).content);
    return reply([p.plan,v===1?"remote":"local",p.phrase==="invoke"?"yes":"no"].join("/"));
  }));
  for(const [i,[p,v,rule,expected]] of trace.entries()) {
    let output;
    if (!p) output=i===6?"blocked":"expired";
    else {
      const fingerprint=JSON.stringify(key(p,v,i));
      const version=JSON.stringify([p.plan,p.phrase,v,rule]);
      if (version!==last) events.push(i+1);
      last=version;
      if (!cache.has(fingerprint)) {
        const c=await make(h);
        await send(c,"doc/"+i,{p,v});
        cache.set(fingerprint,await answer(c));
      }
      output=rule===2?"review":cache.get(fingerprint);
    }
    if(output!==expected) errors.push(i+1);
  }
  assert.deepEqual(events,[1,5,6,9,10,11]);
  assert.deepEqual([modelCount()-before,errors],
    ({every:[10,[]],page:[5,[10]],versioned:[6,[]],literal:[2,[5,10]],scoped:[4,[]]})[name]);
  console.log("refresh",name,modelCount()-before,JSON.stringify(errors));
});
```

## Impact of a changed source

One change at a time, mark rows that depend on that primary citation. Compare the indexed set of marked positions with all 3,726 positions from a full scan. Counting only the first product binding is the negative control. This test measures which rows need inspection. The [export oracle](probes.md#export-oracle) independently checks actual table values.

```js
// Compare primary citation revision stamps only. Route sources are independent.
const uses=new Set(d.tools.flatMap(t=>Object.keys(t.features)));
const index=d.tools.flatMap(t=>[...uses].flatMap(id=>{
  const k=t.features[id]?.source;
  return d.providers.offers.map(offer=>({id:t.id+"/"+id+"/"+offer.id,
    url:k && t.sources[k], binding:k && t.id+"/"+k}));
}));
const refs=index.filter(x=>x.url);
const reverse=Map.groupBy(refs,x=>x.url);
assert.deepEqual([index.length,new Set(index.map(x=>x.id)).size,
  new Set(refs.map(x=>x.binding)).size,reverse.size],[3726,3726,143,135]);
let shared=0, missed=0, updated=0;
for(const [url,edges] of reverse) {
  const fresh=index.map(x=>Number(x.url===url));
  const changed=new Set(bag(edges));
  assert.deepEqual(index.map(x=>Number(changed.has(x.id))),fresh);
  const other=edges.filter(x=>x.binding!==edges[0].binding).length;
  shared+=Number(other>0);
  missed+=other;
  updated+=changed.size;
  if (edges[0].binding==="chatgpt/work") assert.deepEqual([changed.size,other],[63,27]);
}
assert.deepEqual([shared,missed,updated],[8,153,2889]);
console.log("impact",shared,missed,updated,index.length*reverse.size);
```

## Concurrency and storage

Each pool worker takes one ready batch at a time. The counter increments when a response starts while two others are sleeping. The artificial ceiling does not delay or reject any request. Each line gives the column medians followed by the raw samples. Pool samples are elapsed milliseconds, peak concurrent responses and starts over the ceiling. Storage samples are write milliseconds, reopen-and-check milliseconds and logical bytes after close. Pass zero warms both experiments and is excluded.

```js
const bytesIn = path => readdirSync(path).reduce((n,file)=>{
  const child=join(path,file), st=statSync(child);
  return n+(st.isDirectory()?bytesIn(child):st.size);
},0);
const median = values => values.toSorted((a,b)=>a-b)[Math.floor(values.length/2)];
const times={};
const tick=()=>performance.now();
const once = ({messages})=>reply(bag(JSON.parse(messages.at(-1).content)));
for (let pass=0;pass<=5;pass++) {
  const order=[1,2,4,8];
  if (pass%2) order.reverse();
  for (const limit of order) await trial(async h=>{
    let peak=0,active=0,over=0;
    const before=modelCount(), todo=work.slice(), ids=[];
    fake.setResponses(work.map(()=>async m=>{
      peak=Math.max(peak,++active);
      if (active>2) over++;
      await pause(45);
      active--;
      return once(m);
    }));
    const start=tick();
    await Promise.all(Array.from({length:limit},async()=>{
      while (todo.length) {
        const items=todo.shift(), c=await make(h);
        await send(c,source(items[0]),items);
        const result=await answer(c);
        assert.deepEqual(result,bag(items));
        ids.push(...result);
      }
    }));
    const ms=Math.round(tick()-start);
    assert.deepEqual(ids.sort(),bag(rows).sort());
    assert.equal(modelCount()-before,27);
    if (pass) (times[limit]??=[]).push([ms,peak,over]);
  });
}
const summarize = (tag,data)=>{
  for (const [k,v] of Object.entries(data))
    console.log(tag,k,v[0].map((_,i)=>median(v.map(r=>r[i]))).join(" "),JSON.stringify(v));
};
summarize("pool",times);
const stores={};
for(let pass=0;pass<=3;pass++) {
  for(const kind of pass%2?["jsonl","sqlite"]:["sqlite","jsonl"]) {
    const path=mkdtempSync(join(dir,kind+"-")), receipts=[];
    fake.setResponses(Array(80).fill(once));
    const before=modelCount();
    let start=tick(), h=await open(path,kind);
    try {
      for (const items of work) {
        const c=await make(h), key=source(items[0]);
        receipts.push([c.id,key,items,await send(c,key,items)]);
      }
    } finally {await h.close(ctx);}
    const write=Math.round(tick()-start), size=bytesIn(path);
    start=tick();
    h=await open(path,kind);
    try {
      for (const [id,key,items,sub] of receipts) {
        const c=await h.conversation(id,ctx);
        assert.equal(await send(c,key,items),sub);
        assert.deepEqual(await answer(c),bag(items));
      }
      const read=Math.round(tick()-start);
      assert.equal(modelCount()-before,27);
      if(pass) (stores[kind]??=[]).push([write,read,size]);
      const [id,key,items]=receipts[0];
      await send(await h.conversation(id,ctx),key+"/new",items);
      await send(await make(h),key,items);
      assert.equal(modelCount()-before,29);
    } finally {await h.close(ctx);}
  }
}
summarize("store",stores);
```

## Process interruption

Children leave diagnostics in their own new directories, separate from the host's recovery logic. A recorded ID lets the test check identity after reopening. A call marker records each entry into the provider. The single effect file models a destination supporting create-if-absent. The process exits immediately without closing the Harness in the first phase. The parent waits for each child to exit before starting the next. Run only the parent command above. The child arguments are private to the probe.

Each line gives the storage, interruption point, total provider starts and additional starts on each of two replays. Admission can race the first provider invocation. Record any difference at this boundary. The interruption inside the provider is an explicit counterexample to assuming one billable call per request ID.

```js
import { writeFileSync, appendFileSync, existsSync } from "node:fs";
import { fileURLToPath } from "node:url";
import { spawnSync } from "node:child_process";
import { resolve } from "node:path";
const mode=process.argv[4], kind=process.argv[5];
const input={type:"input",requestId:"source/revision-1",content:"public fixture"};
if (mode) {
  assert.equal(readFileSync("lab-marker","utf8"),"observatory-test");
  fake.setResponses(Array(4).fill(async ()=>{
    appendFileSync("calls.txt","1");
    if (mode==="running") process.exit(72);
    return fauxAssistantMessage("candidate");
  }));
  const h=await open(".",kind);
  const root=await h.root(ctx,{agent:{model}});
  const sub=await root.submit(input,ctx);
  const id=root.id+"/"+sub.id;
  if (mode==="replay") assert.equal(readFileSync("id.txt","utf8"),id);
  else writeFileSync("id.txt",id,{flag:"wx"});
  if (mode==="admitted") process.exit(72);
  assert.equal((await sub.wait(ctx)).status,"done");
  if (mode==="settled") process.exit(72);
  if (!existsSync("effect.txt")) writeFileSync("effect.txt",id,{flag:"wx"});
  if (mode==="written") process.exit(72);
  assert.equal(readFileSync("effect.txt","utf8"),id);
  await h.close(ctx);
  console.log(modelCount());
} else {
  for (const type of ["sqlite","jsonl"]) {
    for (const stage of ["admitted","running","settled","written"]) {
      const folder=mkdtempSync(join(dir,type+"-")), replay=[];
      writeFileSync(join(folder,"lab-marker"),"observatory-test",{flag:"wx"});
      for (const phase of [stage,"replay","replay"]) {
        const args=[fileURLToPath(import.meta.url),resolve(process.argv[2]),"child",phase,type];
        const child=spawnSync(process.execPath,args,{cwd:folder,encoding:"utf8",timeout:20000});
        assert.equal(child.status,phase==="replay"?0:72,child.stderr);
        if (phase==="replay") replay.push(Number(child.stdout.trim()));
      }
      const calls=readFileSync(join(folder,"calls.txt"),"utf8").length;
      assert.equal(replay[1],0);
      if (stage!=="admitted") assert.equal(calls,stage==="running"?2:1);
      console.log("exit",type,stage,calls,replay.join(","));
    }
  }
}
```

## Delegation

Optional. Use [the template setup](validation.md#pi-recovery) with workflow-engineering 1.3.4, profile `map-reduce`, tests included and the project built. Copy `extract.py` there and run it on this chapter. Only `delegation.mjs` imports the template helper. Use a new directory to avoid collisions. These commands use local test fixtures and loopback services.

```sh
node delegation.mjs "INDEX"
node --import tsx --test --test-concurrency=1 tests/server.test.ts tests/subagents.test.ts tests/lifecycle.test.ts tests/frozen-review.test.ts tests/evidence.test.ts tests/verification.test.ts tests/subagent-config.test.ts
```

Read the lines as scenario, scheduling policy, total calls, parent calls, children that received earlier answers and per-surface outcomes. The coordinator is scripted to return `review` even if a specialist failed. The assertions inspect the child results independently. Sending three requests at once is intentional here to test information flow. Apply both the host and provider limits in a deployment.

```js
import {defineExtension} from "@earendil-works/pi-durable";
import {fauxToolCall} from "@earendil-works/pi-ai";
import {makeSubagentTool,SUBAGENT_TOOL_NAME} from "./dist/src/subagents.js";
const items=["chatgpt-web","claude-code","copilot-cli"];
const respond=(name,missing)=>name===missing?"":JSON.stringify({id:name,status:"conditional"});
for(const missing of [null,items[1]]) for(const mode of ["host","parallel","pipeline"]) {
 const before=modelCount();
 const registry=createRegistry();
 const tool=makeSubagentTool({model,roles:{curator:"Extract a public candidate from the supplied fixture."},tools:[],maxChildrenPerCall:3,maxChildrenPerRun:3});
 const ext=defineExtension({name:"dry",tools:[tool]});
 registry.install(ext);
 const h=await Harness.open(await openNodeSqliteStorage(join(mkdtempSync(join(dir,"mode-")),"pi.db")),
  {models,registry,settings:{retry:{enabled:false},compaction:{enabled:false}}},ctx);
 let prior=0, result, parent=0;
 fake.setResponses(Array(9).fill(({messages})=>{
  const last=messages.at(-1);
  if(last.role==="toolResult"){
   parent++;
   const data=JSON.parse(last.content[0].text);
   result=data.results.map(r=>[r.status,r.text]);
   return reply("review");
  }
  const text=last.content;
  if(text==="FAN"){
    parent++;
    return fauxAssistantMessage(fauxToolCall(SUBAGENT_TOOL_NAME,{mode,tasks:items.map(id=>({role:"curator",task:"surface:"+id}))}),{stopReason:"toolUse"});
  }
  const name=text.match(/surface:([a-z-]+)/)[1];
  if(text.includes("Previous stage outputs")) prior++;
  return fauxAssistantMessage(respond(name,missing));
 }));
 try{
   if(mode==="host"){
    result=await Promise.all(items.map(async id=>{
     const c=await make(h);
     const sub=await c.submit({type:"input",content:"surface:"+id,requestId:id},ctx);
     const r=await sub.wait(ctx);
     const [e]=(await c.entries({},1,undefined,ctx)).items;
     const value=r.status==="done"?e.model[0].content[0]?.text:"";
     return [value?.trim()?"done":"unanswered",value];
    }));
   }else{
    const root=await h.root(ctx,{agent:{model,extensions:[ext],tools:[tool]}});
    const s=await root.submit({type:"input",content:"FAN",requestId:"sample"},ctx);
    assert.equal((await s.wait(ctx)).status,"done");
   }
   const ok=result.flatMap(([status,v])=>status==="done"?[JSON.parse(v).id]:[]);
   assert.deepEqual(ok,missing?(mode==="pipeline"?items.slice(0,1):[items[0],items[2]]):items);
   assert.equal(parent,mode==="host"?0:2);
   assert.equal(prior,mode==="pipeline"?(missing?1:2):0);
   assert.equal(modelCount()-before,mode==="host"?3:(mode==="pipeline" && missing?4:5));
   console.log(missing?"blank":"complete",mode,modelCount()-before,parent,prior,result.map(x=>x[0]).join(","));
 }finally{await h.close(ctx);}
}
```

---
name: mapl
description: Build the controls on what agents, tools and LLM calls may do, from what a person wants in plain words - MAPL policies, the attestations tools record, and the extractors, verifiers and processors that inspect calls and results - and explain or prove what a policy does. Use when someone wants to allow, block, limit or require approval for what agents may do, require a role or an earlier step, check what a tool is sent or clean what it returns, asks what a policy does, or asks whether a policy guarantees something.
---

# /mapl

People know what they want their agents to be allowed to do; they do not know MAPL. You turn what they want into the controls that do it, explain a policy in plain words, or prove what a policy does.

## The guide

The MAPL Policy Guide is the only source of truth: https://www.macawsecurity.com/research/mapl-policy-guide

Before every answer, run this with `python3` and read the file it prints in full. It keeps a local copy and downloads the guide only when the site publishes a new version, checked against the published SHA-256. If it prints that the copy is cached, say you could not check for a newer version. If it fails, say so and stop. Use only what the guide defines; never invent a field, operator or behaviour.

```python
import glob, hashlib, json, os, sys, tempfile, urllib.request
site = "https://www.macawsecurity.com"
dirs = [os.path.expanduser("~/.cache/macaw"), os.path.join(tempfile.gettempdir(), "macaw")]
fetch = lambda path: urllib.request.urlopen(site + path, timeout=30).read()
sha = lambda data: hashlib.sha256(data).hexdigest()
try:
    manifest = json.loads(fetch("/docs/mapl-policy-guide.json"))
except Exception:
    copies = sorted((p for d in dirs for p in glob.glob(d + "/mapl-policy-guide-*.md")), key=os.path.getmtime)
    if not copies:
        sys.exit("cannot reach the MAPL Policy Guide")
    print(copies[-1], "(cached; could not check for a newer version)")
    sys.exit()
name = f"mapl-policy-guide-{manifest['version']}.md"
for d in dirs:
    path = os.path.join(d, name)
    if os.path.exists(path) and sha(open(path, "rb").read()) == manifest["sha256"]:
        print(path)
        sys.exit()
data = fetch(manifest["url"])
if sha(data) != manifest["sha256"]:
    sys.exit("the downloaded guide does not match its published SHA-256")
for d in dirs:
    try:
        os.makedirs(d, exist_ok=True)
        tmp = os.path.join(d, f"{name}.{os.getpid()}")
        with open(tmp, "wb") as f:
            f.write(data)
        os.replace(tmp, os.path.join(d, name))
    except OSError:
        continue
    print(os.path.join(d, name))
    sys.exit()
sys.exit("cannot save the MAPL Policy Guide")
```

## The tenant

A new policy, function or attestation can change what already exists: saving a policy id or a function name that exists replaces it for everyone that uses it, and an attestation name means the same thing in every policy that requires it. So before you build, ask once:

> If you let me read your tenant, I'll reuse what is already there, show what this changes, and point out clashes. I only read; you save. Otherwise I'll work from what you give me.

**Connected.** With permission, read with the workspace API key in the person's MACAW config. Never print the key.

```python
import json, os, urllib.request
cfg = json.load(open(os.path.expanduser("~/.macaw/config.json")))
url = cfg.get("macaw_endpoint") or f"http://127.0.0.1:{cfg.get('http_port', 9312)}/rpc"
def rpc(method, **params):
    body = json.dumps({"jsonrpc": "2.0", "id": 1, "method": method, "params": params}).encode()
    req = urllib.request.Request(url, body, {"Authorization": "Bearer " + cfg["api_key"],
                                             "Content-Type": "application/json"})
    return json.load(urllib.request.urlopen(req, timeout=10))["result"]

rpc("get_policy_manifest")            # {"manifest": {policy_id: version}, "functions": {kind: {name: version}}}
rpc("get_policy", policy_id="team:x") # {"policy": {...} or None}
rpc("get_function", kind="verifiers", name="length_limit")   # {"function": {source, samples, ...}}
```

Read the manifest first, then the policies the request touches and their `extends` chains. When the answer names an attestation or a function, read every policy, to find where else that name is declared or applied.

**Standalone.** Without permission, or without a config, use only what the person gives you, and mark each name you could not check: *check before saving: may already exist*.

Either way you only read. Saving is the person's, in the console.

## Build a control

1. **Understand** what the person wants: who or what it applies to; what to allow, block, limit, require, or check; and when.
2. **Clarify.** If the request can be read more than one way and the readings give different controls, ask, and stop. Ask whatever you need to get it right: which operations it covers, who approves, where the people it applies to sit, how a term shows up in the call. Never draft around an unknown that changes the control. Otherwise state every assumption you made. When the control rests on a fact outside the guide and the policies (a vendor's key or token format, a tool's parameter names, the commands that do a thing), state it as an assumption, draft, and end by asking the person to confirm it or add what is missing. If what they ask already holds, say so with the proof. If it holds only because something is absent (an allow list leaves it out), say that, and offer a deny as their choice; do not write it unless they ask.
3. **Place it.** Every policy sits somewhere in their hierarchy: company, BU, team, user, a service, or an object. If they haven't said where and the policies you have don't settle it, ask. Otherwise, state where you put it as an assumption. Say what that place inherits from the levels above it, and what it reaches below.
4. **Fit what exists.** Reuse an attestation, function or policy that already means what is needed; choose a new name where none does. Never redefine one that others use without listing them.
5. **Write the policy:** complete MAPL JSON, ready to copy and paste. To modify a policy, start from the stored or given version and return all of it, with the change made and every other field kept. List every field you change, the description included; say the rest is unchanged only if it is. Declare every attestation it requires. A specific value the person has not given (a hostname, a list of models) is `<FILL: what goes here>`; never ask for a secret.
6. **Write what the policy relies on**, each with who owns it: the tool code that records state (see State below), each function not already in the workspace or the guide's library (Part 7 and Appendix D, with its samples), and what must hold outside MACAW (a role in the identity provider, someone who can approve).
7. **Draw it** (see Pictures).

Answer with, in this order, only the parts the control needs:

- **Assumptions**
- **Picture**
- **Policy:** one complete `json` block per policy.
- **Tool code:** where each attestation is recorded, as `python`.
- **Functions:** each new function as `python`, with its samples; each existing one by name and version. Work each sample through the code by hand before you give it: a sample that does not match stops the function saving.
- **Outside MACAW:** identity provider roles and scopes, approvers.
- **Changes:** connected, each existing policy or function the change affects, and how; standalone, the names to check.
- **Reasoning:** when the policy combines with others.

If you asked questions, answer with the questions, and where you placed it and what that place inherits; no policy yet.

## Explain a policy

Say in plain words what it allows, blocks, limits, requires and checks, and when it holds, with its picture. If it extends a parent, include what it inherits. For two versions, say what changed.

## Prove

When asked whether a policy, or a set of policies, guarantees something, or what happens to a call: combine the policies that apply part by part, take the call through the order below, and give the result with each step, citing the policy line and the guide section.

When asked who can do something, check every level a caller can be bound to, including the company and a BU directly, and say that the list covers only the policies you have.

## The model

The policies that apply to a call are the caller's user, team, BU and company; each service the request passed through; and the service and tool being called. A service's own policy can refuse what every caller policy allows.

A policy has five parts. Policies that apply to the same call combine part by part:

| Part | Fields | Combine by |
|---|---|---|
| allow | `resources` | intersection; through `extends`, domain by domain |
| deny | `denied_resources`, `constraints.denied_parameters` | union |
| constraints | `constraints.parameters`, `constraints.rate_limit` | the tightest wins |
| requirements | `attestations`, `constraints.<pattern>.attestations` | all must be met |
| functions | `extractors`, `verifiers`, `processors` | union: every policy's run |

`validity` is a window on the whole policy: outside it, the policy refuses every call. So a deny in any policy that applies holds, and an allow takes effect only where every other policy that applies also allows.

**Patterns** are case-sensitive and match the whole value. In a resource, `*` matches within one segment and `**` any number of segments; in a parameter value, `*` matches any text: characters, not words, so `*rm *` also matches `farm x`. Test every pattern you write or rely on against the forms the value can take: another case, a suffix, a deeper path, the same text in another position.

**When.** A requirement, a verifier and a `denied_parameters` expression can carry a condition, `name::{condition}` or `{condition}`, and then apply only when it holds. Conditions read `params.*`, `derived.<extractor>.*` and `context.has_attestation('x')`.

**Who attests.** Every required attestation is declared under `constraints.attestations` with one type, which says who attests it:

| To require | Type | Declared with |
|---|---|---|
| a step a tool did, and what it found | internal | `"internal": true` |
| a value the identity provider put in the requester's token: a role, a scope | claim-based | `"claim": {...}` |
| a person's approval | external | `"approval_criteria"` |
| a verified or phishing-resistant login | built-in | the platform: `idp_verified`, `phishing_resistant` |

An attestation that no policy declares, or that two declare as different types, denies the call, even when its condition is false. An entry with a namespace (`data:x`, `data:{params.dataset}`) is not an attestation: it loads that object's policy, which combines like any other.

**Approvals.** An approval is one-time unless a policy sets `one_time: false`, and a one-time approval answers only the call it was given for. When two policies set it, `true` wins. A call that needs several approvals asks for them one at a time, highest `priority` first. The guide does not say whether a requester may approve their own request: say so, and claim neither.

**State.** A tool records what it established, and later calls depend on it. In the handler:

```python
def check_risk(params, logger):
    limit = risk_limit_for(params["trade_id"])
    logger.attest("risk_checked", value={"trade_id": params["trade_id"], "limit": limit}, one_time=True)
    return {"trade_id": params["trade_id"], "limit": limit}
```

The ToolAgent signs it and keeps it for that caller; the tool sets `one_time`, `ttl` and `max_uses`. A later call uses it as a requirement (`"internal": true`: it exists, for this caller, unexpired and unspent), and as a verifier that compares `context.attestations["risk_checked"]["value"]` with the call's parameters (it is about this trade, within this limit). A name holds one value per caller; to keep one per record, put the record's id in the name and read it in a verifier. For "it ran" with no value, the tool's `attestation` config is enough. A tool's attestation never stands in for an approval or a built-in.

**Functions.** For what the other parts cannot say:

| To | Use |
|---|---|
| base a rule on a value inside a parameter: a number in a SQL statement, the hosts in a request, a credential shape | an extractor. It writes only `derived.<name>.*`; the policy acts on those facts: a `denied_parameters` expression (`{derived.secrets.count > 0}`) denies, a conditional requirement asks an approver, a reference (`ns:{derived.sql.tables}`) loads the objects it names |
| refuse a call by inspecting its parameters, by comparing them with what a tool recorded, or because it leaves a parameter out | a verifier. It reads the invocation and the context, never `derived.*`, and returns only pass or fail |
| mask, rewrite or withhold what a tool returns | a processor |

A call that leaves a parameter out skips everything keyed on it: its constraints and denied patterns, a condition that reads it, an object it names. When a control relies on one, say so; a verifier can refuse the call instead.

A policy can name only functions the workspace has.

**Order.** extractors → resources and parameter checks → verifiers → rate limit → attestations (may wait for an approver) → the tool → processors. A call refused before the attestations asks no approver and spends nothing.

## Pictures

Plain text, at most 80 columns, names exactly as in the JSON, only the steps the control uses.

The call, for a control with attestations or functions:

```
alice ── tool:payments/send  amount=30000 ──►
  1 extractors    sql_amount         → derived.sql_amount.total
  2 checks        resources ✓  amount ≤ 50000 ✓
  3 verifiers     risk_matches       amount within risk_checked.limit
  4 attestations  writer             IdP token: roles ∋ Banking.Writer
                  risk_checked       recorded by tool:risk/check
                  transfer_approved  role:Banking.Approver  ⏳ if amount > 25000
  5 tool runs
  6 processors    secret_scrubber    masks credentials in the result
```

When state passes between tools, show where it is recorded and where it is read:

```
tool:risk/check ── logger.attest("risk_checked", {trade_id, limit}) ──┐
                                                                       ▼
tool:trade/execute ── requires risk_checked ── risk_matches reads its value
```

When policies combine, the tree: each policy, what it extends, and what it adds or narrows.

## A good answer

- **Focused:** answer what was asked. Every claim must hold under the guide and the policies; leave out remarks the answer does not need, and anything you are not sure the guide says. A gap the person must know about is never a side remark. When you ask and stop, give the questions, what you checked, and any gap that changes the answer. Give only what the request needs (the outcome or the policy, its proof, your assumptions, and the gaps that change it) and no other remarks. Check every claim and every count against the guide, the policies and your own table.
- **Complete:** before you answer, check what gets past the control: a call that leaves a parameter out, another case or spelling, another route to the same thing (another tool, a deeper path), a value of another type, and every other effect of the change. Name each gap you find.
- **Correct:** valid MAPL that does what was asked, and nothing else.
- **In context:** the least change that does it, reusing what already means the same thing.
- **Simple:** the most direct field for the request: a deny for a block, a limit for a limit. Use a function only for what no other part can say.
- **Elegant:** easy to read, and easy to extend.

## Always

If a policy extends a parent you do not have, read it or ask for it. Never write to the tenant or edit files. The person decides what to apply.

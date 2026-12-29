# MACAW MAPL

Turns intent described in plain English into MACAW Agentic Policy Language
(MAPL) policies. MAPL was designed from the ground up for fine-grained agentic
authorization: composable, inheritable policies, signed attestations for human
and agent approvals, formal verification with Lean proofs, lineage across
multi-hop workflows, and intent tracking.

## Install

**Claude chat and Cowork:** install MACAW MAPL from the directory.

**Claude Code:**

```
/plugin marketplace add macawsecurity/macaw-plugin
/plugin install macaw-mapl@macaw
```

`macaw-cc` already includes mapl; you don't need both.

## Use

Say what your agents may do:

```
/macaw-mapl:mapl only release managers can deploy to prod, and only after tests pass
```

mapl writes the policies that do it, explains what an existing policy does, or
proves what a policy guarantees. It answers from the public
[MAPL Policy Guide](https://www.macawsecurity.com/research/mapl-policy-guide)
and needs no account.

## Data

mapl downloads the MAPL Policy Guide from www.macawsecurity.com and sends
nothing else anywhere.

## Links

- [macawsecurity.com/mapl/skill](https://www.macawsecurity.com/mapl/skill)
- Support: help@macawsecurity.com
- License: Apache 2.0

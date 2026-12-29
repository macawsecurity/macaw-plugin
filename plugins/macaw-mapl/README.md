# MACAW MAPL

Specify controls for AI in plain English, and this skill converts them into MACAW Agentic Policy Language (MAPL) policies for enforcement and verification. MAPL was designed from the ground up for fine-grained agentic authorization: composable, inheritable policies, signed attestations for human and agent approvals, formal verification with Lean proofs, lineage across multi-hop workflows, and intent tracking.

## Example

You say:

> Spin up a credit desk under markets: IG corporate bonds only, 2m a ticket, trades over 1m need a desk head.

mapl writes:

```json
{
  "policy_id": "team:credit-desk",
  "extends": "bu:markets",
  "resources": ["tool:oms/place_order"],
  "attestations": [
    "desk_head_approved::{params.notional > 1000000}"
  ],
  "constraints": {
    "parameters": {
      "tool:oms/place_order": {
        "asset_class": ["corporate_bond"],
        "rating": ["investment_grade"],
        "notional": { "type": "number", "min": 0, "max": 2000000 }
      }
    },
    "attestations": {
      "desk_head_approved": {
        "approval_criteria": "role:desk-head",
        "timeout": 300,
        "one_time": true
      }
    }
  }
}
```

The policy extends `bu:markets`, so it can only narrow what the business unit allows. Orders over 1m wait for a desk head's signed approval, which is good for one trade.

## What it builds

- **Policies:** allow, deny, limits, approvals and validity windows, placed in your own hierarchy: company, BU, team, user, service, object.
- **Tool-recorded state:** a tool records what it established, signed for each caller, and later calls depend on it. For example, "only execute the trade you were quoted."
- **Functions:** your own checks around the call. An extractor pulls the amount out of a SQL statement, a verifier refuses a call that doesn't match the quote, a processor masks SSNs in an LLM reply.
- **Identity:** a role or scope from the identity provider's token, such as `role:Deploy.Prod`, or a person's approval.

It also explains what an existing policy does, and proves what a policy guarantees for a call.

## Install

**Claude chat and Cowork:** install MACAW MAPL from the directory.

**Claude Code:**

```
/plugin marketplace add macawsecurity/macaw-plugin
/plugin install macaw-mapl@macaw
```

Then say what you want:

```
/macaw-mapl:mapl only release managers can deploy to prod, and only after tests pass
```

`macaw-cc` already includes mapl; you don't need both.

## How it works

mapl answers from the public [MAPL Policy Guide](https://www.macawsecurity.com/research/mapl-policy-guide). It downloads the guide from www.macawsecurity.com, keeps a copy in `~/.cache/macaw`, and checks it against the published SHA-256.

If you have a MACAW workspace, mapl can also read the policies and functions already in it, so a new policy reuses what is there and doesn't clash with it. It asks first. With your permission, it reads the workspace API key and endpoint from `~/.macaw/config.json` on your machine and makes read-only calls to your MACAW control plane: the policy manifest, individual policies, and functions. It never prints the key and never writes anything; you save policies in the MACAW console.

Without your permission, or without a MACAW config file, it works only from what you give it and needs no account.

## Links

- The MAPL skill: [macawsecurity.com/mapl/skill](https://www.macawsecurity.com/mapl/skill)
- Support: help@macawsecurity.com
- License: Apache 2.0

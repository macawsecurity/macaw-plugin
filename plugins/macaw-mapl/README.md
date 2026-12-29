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

Install MACAW MAPL from the Claude directory. In Claude Code, follow [Claude Code's plugin instructions](https://code.claude.com/docs/en/plugins/install) with the marketplace in [github.com/macawsecurity/macaw-plugin](https://github.com/macawsecurity/macaw-plugin).

Then say what you want:

```
/macaw-mapl:mapl only release managers can deploy to prod, and only after tests pass
```

`macaw-cc` already includes mapl; you don't need both.

## How it works

mapl answers from the [MAPL Policy Guide](https://www.macawsecurity.com/research/mapl-policy-guide), version 3.9.0, which ships inside the plugin. It makes no network calls, runs no code, and reads nothing but its own copy of the guide. To check a new policy against ones you already have, paste them in; mapl reuses what is there and points out clashes. You save policies in the MACAW console.

Each new version of the guide ships as a new version of the plugin.

For live access to your MACAW workspace from Claude Code, use the `macaw-cc` plugin.

## Links

- Documentation: [macawsecurity.com/mapl](https://www.macawsecurity.com/mapl)
- The MAPL skill: [macawsecurity.com/mapl/skill](https://www.macawsecurity.com/mapl/skill)
- Support: support@macawsecurity.com
- License: Apache 2.0

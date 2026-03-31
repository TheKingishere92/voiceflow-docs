---
title: MandateZ Security Integration
description: Add cryptographic identity, OWASP Agentic Top 10 compliance, and tamper-proof audit trails to Voiceflow agents.
---

# MandateZ Security Integration for Voiceflow

[MandateZ](https://mandatez.mintlify.app) is the neutral trust infrastructure layer for AI agents. It gives every Voiceflow conversational agent a cryptographic identity, policy enforcement, human oversight gates, and a tamper-proof audit trail — addressing the [OWASP Agentic AI Top 10](https://owasp.org/www-project-agentic-ai-top-10/) security risks.

## Install

```bash
npm install @mandatez/sdk
```

## Setup

```typescript
import { generateAgentIdentity, MandateZClient } from '@mandatez/sdk';

// 1. Generate a cryptographic identity for your Voiceflow agent
const identity = await generateAgentIdentity();

// 2. Initialize the MandateZ client
const client = new MandateZClient({
  agentId:         identity.agent_id,
  ownerId:         'your_org_id',
  privateKey:      identity.private_key,
  supabaseUrl:     process.env.SUPABASE_URL!,
  supabaseAnonKey: process.env.SUPABASE_ANON_KEY!,
});
```

## Wrapping a Voiceflow Agent

Track every action your Voiceflow conversational agent performs with a signed, tamper-proof event:

```typescript
// Track dialog interactions with cryptographic signatures
const event = await client.track({
  action_type: 'read',
  resource: 'voiceflow/user-input',
});
// → Ed25519-signed event emitted to your audit stream

// Track API calls from custom blocks
await client.track({
  action_type: 'call',
  resource: 'voiceflow/api-step',
});

// Track data exports from conversation flows
await client.track({
  action_type: 'export',
  resource: 'voiceflow/conversation-transcript',
});
```

## OWASP Agentic AI Top 10 Coverage

MandateZ addresses these OWASP Agentic AI risks for Voiceflow deployments:

| OWASP Risk | MandateZ Control |
|---|---|
| **A01 — Agent Identity Spoofing** | Ed25519 cryptographic identity per agent |
| **A02 — Unauthorized Actions** | Policy engine with allow/block/flag rules |
| **A03 — Missing Audit Trails** | Every action signed and logged to tamper-proof stream |
| **A04 — No Human Oversight** | Approval gates with Slack/webhook alerts, auto-block on timeout |
| **A05 — Uncontrolled Data Access** | Resource-level policy enforcement with wildcard matching |

## Policy Enforcement

Define rules that control what your Voiceflow agents can and cannot do:

```typescript
// Policies are enforced before any action executes
// Actions matching 'flag' rules pause for human approval
// Actions matching 'block' rules are rejected immediately
const oversight = {
  require_human_approval: ['export', 'delete', 'payment'],
  alert_channel: 'slack',
  timeout_seconds: 300,
  timeout_action: 'block',
};
```

## Links

- [MandateZ Documentation](https://mandatez.mintlify.app)
- [npm: @mandatez/sdk](https://www.npmjs.com/package/@mandatez/sdk)
- [GitHub: mandatez/core](https://github.com/mandatez/core)

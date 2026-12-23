# Aegisora

**An agent proposes. Aegisora decides.**

Aegisora is an open-source runtime security layer for AI agents. It evaluates a tool call **before it runs** and returns one of three decisions:

| Decision | Meaning |
|---|---|
| `ALLOW` | The action may run. |
| `BLOCK` | The action must not run. |
| `ESCALATE` | The action needs human review first. |

## Quick start

Requires Node.js 22 or later.

```bash
npm install @aegisora/sdk@5.0.0
```

Save as `quickstart.mjs`:

```js
import { AegisoraClient } from "@aegisora/sdk";

const client = new AegisoraClient();
const agentId = "support";
client.agent({ name: agentId });

const [lookup, refund] = client.protectTools({
  agentId,
  contract: {
    contractId: "ticket-42",
    agentId,
    allowedTools: ["crm.lookup", "payments.refund"],
    approvalRequiredTools: ["payments.refund"],
  },
  tools: [
    { name: "crm.lookup", description: "Look up a customer", execute: () => "Ada" },
    { name: "payments.refund", description: "Refund a payment", execute: () => "refunded" },
  ],
});

console.log(await lookup.execute({}));

try {
  await refund.execute({});
} catch (error) {
  console.log(error.message);
}
```

Run it:

```bash
node quickstart.mjs
```

Expected output:

```text
Ada
[ENFORCEMENT:ESCALATE] Execution requires permission review.
```

Give your agent only the wrapped tools, never the raw handlers.

## Documentation

- [Getting started](https://github.com/aegisora-ai/aegisora/blob/main/docs/getting-started.md)
- [Policies](https://github.com/aegisora-ai/aegisora/blob/main/docs/policies.md)
- [Architecture](https://github.com/aegisora-ai/aegisora/blob/main/docs/ARCHITECTURE.md)
- [Threat model](https://github.com/aegisora-ai/aegisora/blob/main/docs/security/THREAT_MODEL.md)
- [Troubleshooting](https://github.com/aegisora-ai/aegisora/blob/main/docs/troubleshooting.md)
- [FAQ](https://github.com/aegisora-ai/aegisora/blob/main/docs/faq.md)

## Project

- [Latest release](https://github.com/aegisora-ai/aegisora/releases/latest)
- [Roadmap](https://github.com/aegisora-ai/aegisora/blob/main/ROADMAP.md)
- [Contributing](https://github.com/aegisora-ai/aegisora/blob/main/CONTRIBUTING.md)
- [Report a security issue](https://github.com/aegisora-ai/aegisora/blob/main/SECURITY.md) (please report privately)
- [Discord](https://discord.gg/8CM3PpQRT5)
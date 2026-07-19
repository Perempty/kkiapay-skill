# kkiapay-skill

A portable agent skill for integrating **KKiaPay** payments (mobile money & card, Benin and West Africa) — usable by any AI coding agent.

It encodes the one rule that keeps a KKiaPay integration safe: a payment is only real once it has been **verified server-side**. The client `success` event and the webhook payload are signals, not proof.

## What it covers

- The two-step flow: client widget → `transactionId` → server `verify()`.
- Client integration: vanilla JS (web component / CSS class / JS call), React & Next.js, notes for Vue/Nuxt/Angular/Svelte.
- Server verification & refund: Node.js, PHP, Python.
- Webhooks: signature verification (`x-kkiapay-secret`), payloads, idempotency.
- Sandbox test numbers and cards; sandbox → production checklist.

Written against the KKiaPay **v1** API. Verify package versions (npm/composer/pip) before shipping.

## Install

**With [skillkit](https://github.com/skillkit) (adapts to your agent automatically):**

```bash
skillkit install Perempty/kkiapay-skill --skill=kkiapay
```

**Manual copy (any agent that reads a skills folder):**

```bash
git clone https://github.com/Perempty/kkiapay-skill
cp -r kkiapay-skill/kkiapay ~/.claude/skills/   # or your agent's skills dir
```

The skill is a single `kkiapay/SKILL.md` plus `kkiapay/references/*.md` in plain Markdown — copy the folder anywhere an agent can read it.

## Layout

```
kkiapay/
  SKILL.md              # two-step flow, cardinal rule, quickstart, steps
  references/
    client.md           # widget: vanilla, React/Next, attributes
    server.md           # verify/refund: Node, PHP, Python
    webhooks.md         # signature verification, payloads
    sandbox.md          # test numbers & cards
```

## License

MIT — see [LICENSE](LICENSE).

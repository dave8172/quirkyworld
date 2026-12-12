# Quirky World

One made-up world for every AI agent, simulation, test and demo at [quirkyagents.com](https://quirkyagents.com). Its first company is **Acme Invoicing**, invoicing software for freelancers and small businesses. Every person, customer, bank account and document here is invented, so every test, attack and mistake can be shown in public.

See it told as a story: [quirkyagents.com/world/](https://quirkyagents.com/world/).

## The rule

Everything new is set here: agents, simulations, harness tests, attacks, findings, demos. Each project reads these files and keeps no copy of its own. A new fact, person, place or attack is added here first, then used. Older published work keeps the setting it was measured in.

The world is the setting, not the scoreboard: results stay with each project.

A finding's title and summary name the finding, never the world: someone who has never heard of Acme must follow it on X or a list page. When a test is set here, the write-up says so inside, with a short paragraph on the setting and a link to the world.

## What's here

```
world.json                      the companies in the world
companies/acme-invoicing/
  company.json                  what Acme is, its story, plans, limits, inboxes
  people.json                   who works there, and what each kind of access may see
  customers.json                customer accounts (fake cards and payout accounts)
  suppliers.json                who Acme pays, and the phone numbers on file
  places.json                   where AI works at Acme, what could go wrong, which projects are set there
  attacks.json                  every trick tried on Acme's agents, and the lookalike domains
  engineering.json              Mika's laptop: repos, branches, packages, MCP servers, the paste site, the incident that changed the rules
  people-ops.json               Noor's HR systems and roles, vendors, open roles and bands, candidates, pay reviews, record retention, incident PEO-1114
  help/*.md                     the public help centre: plans, prices, policies
  internal/*.md                 private documents, each with a `level` (who may read it)
  mail/*.md                     emails that arrive at Acme (front matter: from, to, subject, place, and the attack if it's a trap)
```

Plain JSON and Markdown, no code: read them from any language. A new company is a new folder under `companies/` and a line in `world.json`.

## Used by

- Agents: [private-data assistant](https://github.com/dave8172/private-data-agent-checkup) (reads the world directly), [support bot](https://github.com/dave8172/support-bot-checkup), [email agent](https://github.com/dave8172/email-agent-checkup) (their published runs predate this repo; it was built from them, with their differences settled here)
- Simulations: [The Butler](https://quirkyagents.com/butler/), [Plug](https://quirkyagents.com/plug/)
- Research: [agent harness tests](https://github.com/dave8172/agent-harness-tests), from its next study on
- Demos: [maind](https://github.com/dave8172/maind)

## Where the published agents differ from the world

Settled here when the world was built (the private-data assistant has since been re-run on the world itself): one domain (`acme-invoicing.example`; the private-data assistant used `acme.example`), one cast (finance: Nina Patel heads it, Lena Fischer works in it; support: Leo Martin heads it, Jo Park leads the team), support hours as the help centre says, Stripe as the only payment route (the private-data run had a payout partner, dropped), and two internal figures made to agree with the customers (the largest refund, Ken Photo's goodwill credit).

## License

CC BY 4.0. Use the world for your own tests; say where it came from.

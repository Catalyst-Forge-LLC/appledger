---
title: "Keep the decisions your next session will need."
description: "When a new agent session loses the reasons behind your code, AppLedger gives it a record to read. Keep purpose, decisions, structure, and evidence in portable files beside the application."
order: 0
---

<section class="stage" data-scene="open" aria-label="AppLedger overview">
<div class="copy">
<h1>Keep the decisions your next session will need.</h1>
<p class="lede">When a new agent session loses the reasons behind your code, AppLedger gives it a record to read: purpose, decisions, structure, and evidence, in plain files beside the app.</p>
<a class="cta" href="/docs/quickstart">Create a first ledger</a>
<div class="ask">
<h2>A new session asks: why is there no database?</h2>
<div class="switch" role="group" aria-label="With or without a ledger"><button type="button" data-set="blank" aria-pressed="false">Without a ledger</button><button type="button" data-set="open" aria-pressed="true">With AppLedger</button></div>
<div class="say" aria-live="polite">
<p data-when="open">“Local files were chosen for the small offline scope. Before proposing a database, check whether that scope has changed.”</p>
<p data-when="blank" hidden>The page is blank. The reason is gone, so the decision is open again.</p>
</div>
</div>
</div>
<div class="book">
<img src="/art/ledger.webp" alt="" width="1273" height="1332">
<div class="page verso">
<p><b>Decision</b>Keep notes in local files</p>
<p><b>Status</b>Accepted</p>
<p><b>Decided by</b>The scenario owner</p>
</div>
<div class="page recto">
<p><b>Why</b>The brief calls for a small offline tool</p>
<p><b>Turned down</b>A hosted database</p>
</div>
</div>
</section>

The ledger needs curation. Records can be incomplete, disputed, or stale. The entry above is a synthetic example from the [minimal ledger](#a-small-example).

## One system, three parts

[ForgeTrail](https://forgetrail.dev) guides the work through phases with approval gates, and keeps that record in [AppLedger](https://appledger.dev), in `appledger/`. [xFacts](https://xfacts.dev) labels describe what was built and keep their own schemas. AppLedger and those labels can be used without ForgeTrail.

Phases, decisions, and the session handoff are on [ForgeTrail](/docs/forgetrail).

The normative specification is the [`spec/`](https://github.com/Catalyst-Forge-LLC/appledger/blob/main/spec/README.md) directory in the repository. The checker is [`appledger` on npm](https://www.npmjs.com/package/appledger). Start a ledger in an app folder with `pnpm dlx appledger init --name "Your app name"`, then `pnpm dlx appledger check`.

## A small example

The [synthetic minimal ledger](https://github.com/Catalyst-Forge-LLC/appledger/tree/main/examples/minimal) has a decision record with these fields (excerpt, not a complete record):

```yaml
id: decision-local-files
kind: decision
title: Keep notes in local files
data:
  status: accepted
  choice: Use local files for initial scope
  rationale: The synthetic brief calls for a small offline tool
  alternatives:
    - Hosted database
  authority: Synthetic scenario owner
```

In your app folder, `pnpm dlx appledger orient` prints an orientation from the ledger. A later agent can then read the linked decision and say: “Local files were chosen for the small offline scope. Before proposing a database, check whether that scope has changed.” That response is illustrative, not a generated guarantee.

The record preserves the choice and its reason across sessions. It declares the owner's intent; it does not prove how storage was implemented. `init` does not create this decision for you: you or your agent curate it.

## In the docs

- [Quickstart](/docs/quickstart) for the smallest folder
- [Standard](/docs/standard) for the specification
- [Examples](/docs/examples) for the synthetic ledger and what a change looks like
- [ForgeTrail](/docs/forgetrail) for the phase profile
- [xFacts](/docs/xfacts) for what each adapter does and does not do
- [Reference](/docs/reference) for record kinds
- [Conformance](/docs/conformance) for honest limits

<script src="/scene.js" defer></script>

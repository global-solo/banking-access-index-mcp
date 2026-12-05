# banking-access-index-mcp — project configuration

MCP server over the **Global Solo Banking Access Index**: what 19 US business banking providers
publish about applicants who are not US tax residents but own a US LLC, across 8 countries.
**GS's first public repo** (2026-09-22). MIT server code over a CC-BY-4.0 dataset.

**This repo owns the server, not the data.** The dataset's source of truth is
`~/Projects/global-solo/app/src/data/banking-access-index.json`, published at
`https://www.globalsolo.global/data/banking-access-index.json`. Corrections to any claim go
through the GS repo and its `.claude/rules/vendor-claims.md` — never edited here.

## Three things that must not be broken

1. **Never compute a claim count.** The count is kept in the GS repo (`claim_count`, 320 as of
   2026-10-27) under a stated rule (`claim_count_note`): only claims that survived a refute-first
   pass count — 239 of 268 in July, plus the later dimensions' surviving claims. The public export
   this server reads carries neither field. Counting the JSON yourself publishes a second figure
   under a different rule. Quote `methodology` instead; its "239 of 268" describes the July pass,
   which is what the README says too.
2. **`restrict_kind` and `unknown_kind` are carried, never flattened into `status`.** The
   methodology is explicit that the reader outcome is identical across the three `restrict_kind`
   values while the provenance is not, and the dataset is about the provenance. Collapsing them
   removes the reason this server exists.
3. **FROZEN voice applies to every user-visible string** — tool titles, descriptions, notes,
   README. Banned: should, must, recommend, consider, ensure, guarantee, will prevent, will avoid,
   will solve, is illegal, is compliant, is fraud, most people, typically, best practice. Absence
   from a prohibited list is never rendered as acceptance. Check:
   `grep -oniE "\b(should|must|recommend|consider|ensure|guarantee|typically|best practice)\b" src/*.ts README.md`

## Commands

```bash
npm run build         # tsc → dist/
npm run typecheck     # tsc --noEmit
node dist/index.js    # run over stdio

node scripts/submit-pr.mjs        # push + verify npx install + fork + open the PR
node scripts/open-pr.mjs          # open the PR alone, via the API (idempotent)
node scripts/add-glama-badge.mjs  # add the Glama badge to the PR; gates on the server page + badge TEXT
node scripts/disclose.mjs         # prepend the affiliation disclosure to our PR body
```

⚠️ **The scripts run in Jett's own terminal, not in the agent sandbox** — they need `gh`, which
cannot reach the macOS keychain from inside the sandbox and reports a working token as invalid.

## Directory listing status

- **PR [#14903](https://github.com/punkpeye/awesome-mcp-servers/pull/14903)** — open, waiting on a
  maintainer. Last rebuilt 2026-10-28 as 666e68a after its second merge conflict; read `clean` the
  same morning. Outcome read: GS row `baix-mcp-outcome-read`. Glama prerequisite: listed 2026-09-23 (Dockerfile +
  start-and-introspect check + badge on line 2574), then **claimed 2026-10-01**. The maintainer also
  requires an owner claim, which is why `glama.json` exists. Do not delete it: for an org-owned repo,
  Glama lets only a GitHub user listed in `maintainers` claim the listing. Badge now reads rated **A**.
- ⚠️ **Never gate on the Glama badge's status code.** That endpoint returns 200 for any path and
  serves a placeholder reading "This MCP server is not listed on Glama" — a status-code check would
  push a badge announcing the thing it was meant to prevent. Gate on the server page (200 vs 404)
  and the badge body text, and run the nonsense-repo negative control after touching it.
- Placement: the entry first went at the end of Finance & Fintech, following merge behaviour
  (#14491 had appended there). That slot conflicted with every later merge (2026-10-08 and
  10-23), so on 2026-10-28 it moved inside the alphabetical run, after
  `glaksmono/finbud-data-mcp`. If it conflicts again, rebuild the single line on upstream main
  in that same place. Do not move it back to the end. Reasoning: GS
  `docs/internal/offdomain-mention-channels.md` § Outcome of the S240 submission.
- The PR title ends in `🤖🤖🤖`, the list's opt-in for agent-authored PRs. It has been there since
  the PR was opened, on purpose: it discloses agent authorship. Keep it.
- **Plugin (2026-11-17) = a skill, NOT this server.** `plugins/banking-access-index/` holds one
  skill (`skills/banking-access-index/SKILL.md`) that reads the public CSV/JSON from
  globalsolo.global; `.claude-plugin/marketplace.json` at the root makes the repo its own
  marketplace (`global-solo`). **Why no MCP server inside it:** Anthropic's portal blocks any
  local (stdio) MCP server unless the submitting org is Verified, and Verified cannot be applied
  for (Anthropic decides it in review). v0.1.0 bundled the server via a pinned `npx` and failed
  exactly that check on 2026-11-17. A remote MCP at a public URL may stay in a plugin — that is
  the path if a hosted endpoint is ever built. Codex reads the same marketplace files (verified
  with v0.1.0 in an isolated `CODEX_HOME`). The skill names CSV columns and JSON keys
  (`countries.<country>.status/restrict_kind/unknown_kind/evidence`): **rename one in the GS
  export and the skill silently breaks** — grep SKILL.md after any schema change. OpenAI's plugin
  directory takes a stdio server only from an OpenAI-allowlisted org.
- **npm is deliberately unpublished.** bypass-2FA tokens lose direct publishing 2027-01, so
  `npx github:…` was made to work instead (the `prepare` script). If npm reach is ever wanted, the
  durable path is Trusted Publishing via GitHub Actions OIDC.

## Conventions

TypeScript strict + ESM · conventional commits · `data/banking-access-index.json` is a **snapshot**
refreshed by GS's `app/scripts/build-baix-exports.mjs` on every dataset change (since 2026-12-05; it had drifted for a month before that — commit and push here after it prints `MCP snapshot refreshed`), and the server prefers the live URL and reports which
one answered as `provenance.origin`.

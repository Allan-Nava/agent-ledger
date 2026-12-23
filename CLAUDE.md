# CLAUDE.md

Instructions for Claude Code (and other AI agents) working in this repository.

## What this is

agent-ledger reads Claude Code's own transcripts and says what each session, branch or day cost:
tokens, cache reads, peak context, list price. A Node command-line tool, MIT, public, on npm as
`@allan_nava/agent-ledger`. The README explains the columns; [CONTRIBUTING.md](CONTRIBUTING.md) has
the prices, the brand assets and the release runbook.

## Rules

- **Zero dependencies, Node 18 or newer, no build.** CI runs the tests on Node 18, 20, 22 and 24
  with no install.
- **Nothing leaves the machine.** No network call, no API key: the tool reads local files.
- **Usage is counted once per `message.id`.** Claude Code writes one response as several entries,
  each repeating the full `usage`; summing entries roughly doubles every figure.
- **Subagents belong to the session that launched them**: their tokens and cost are added to its
  row, while the peak context is the main thread's alone.
- **A model with no price is never priced at zero.** It is marked `*` and left out of the cost.
- **Prices are dated.** Check every row of `src/pricing.mjs` against the current pricing page before
  a release and move `PRICES_AS_OF` with it, even when nothing changed; never from memory.
- **Sample data is synthetic.** The site and its report come from `scripts/sample.mjs`; never put a
  real transcript, path or project name in the repository.
- **Keep the docs true.** A changed flag or column changes the README and `--help` in the same
  commit.

## Layout

```
bin/agent-ledger.mjs   the CLI
src/claude-code.mjs    finds and reads the transcripts, subagents included
src/pricing.mjs        the price table and the cost of one response
src/report.mjs         the tables, --json, --html and --compare
test/ledger.test.mjs   node --test
scripts/site.mjs       builds site/dist/ from site/index.html and the synthetic sample
assets/                logo.svg is the single source; not in the npm package
```

## Commands

```bash
npm test
node scripts/site.mjs
npm pack --dry-run
```

## Releases

Bump `package.json`, then push a tag `vX.Y.Z`: `release.yml` publishes to npm over OIDC, cuts the
GitHub release and closes the milestone. Never rename `release.yml` and never give its `setup-node`
a `registry-url`: both break the publish. Never run `npm publish` or `npm login` for the owner.

## Git

Commits are authored as the repository owner, with no co-author trailer and no AI attribution in
commits, pull requests or issues. Everything in English.

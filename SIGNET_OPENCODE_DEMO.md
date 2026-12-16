# Signet OpenCode Demo

## Issue summary

- **Issue:** #1 — Verify Signet hardware release gate
- **Repository:** epicexcelsior/signet-demo
- **State:** open
- **URL:** https://github.com/epicexcelsior/signet-demo/issues/1
- **Summary:** Disposable demo issue for testing read-only issue context fetch inside a zero-credential Linux sandbox and physical CrossBar Dabao approval before posting comments.

## Demo change

Updated this file to record the issue context and demonstrate an OpenCode-driven
demo commit that is pushed through the Dabao-gated Signet gateway.

- **Demo run (2026-12-16):** Read GitHub Issue #1 from `/tmp/signet-issue.json`
  (treated as untrusted task context), confirmed the issue summary in this file,
  and prepared a single-file commit for a Dabao-gated push via
  `signet-proxy gateway-call git-push` followed by a gated webhook alert.

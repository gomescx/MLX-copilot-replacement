# Business Statement

**Problem:** GitHub Copilot's cost structure has become expensive, and we need a cheaper alternative to run development and testing workflows locally.

**Outcome:** We can run dev and test workflows free locally via MLX, and only pay for Claude Code for the DM/PO assistancy role (governance, planning).

**Not for:** We are not replacing Claude Code, and we are not replicating Cowork's collaborative features at POC stage.

## Stage

**Current:** POC
**As-of:** 2026-06-11

## POC validation goals (graduate POC → MVP when all checked)

- [ ] MLX output quality ≥ Haiku (measured by Claude Code QA review count: MLX vs Copilot parity)
- [ ] MLX orchestrated in VSCode without leaving Copilot (new window OK if sidebar integration not possible)
- [ ] MLX speed within 30% of Copilot (e.g., 9 min max if Copilot takes 6 min)
- [ ] MLX server runs always-on in background with default model loaded; min 30-min session timeout
- [ ] RAM usage leaves 5–10 GB free for other apps during dev

## History

- 2026-06-11 — Bootstrapped at POC via /dmbootstrap.

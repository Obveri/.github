<div align="center">
  <h1>Obveri</h1>
  <p><strong>The Black Box for AI Agents</strong></p>
  <p>Local resource continuity, admission preflight, and verified cleanup for coding agents.</p>
  <p>
    <a href="https://obveri.com">Website</a> &middot;
    <a href="https://github.com/Obveri/obveri">Repository</a> &middot;
    <a href="https://github.com/Obveri/obveri#quick-start">Quick Start</a> &middot;
    <a href="https://github.com/Obveri/obveri/blob/main/SECURITY.md">Security</a>
  </p>
</div>

---

### Observe. Verify. Proceed.

Modern coding agents spawn dev servers, background workers, ports, and git worktrees across parallel sessions — and often leave conflicts behind. **Obveri** acts as a tamper-evident **Black Box** on your local machine so every agent and human can see exact runtime ownership before touching a running process.

- **Admission Preflight** — Detects active leases, port conflicts, and unknown listeners (ALLOW / BLOCK) before a new job starts.
- **Runtime Identity Continuity** — Matches exact PID + start_time + boot_id with SHA-256 tamper-evident audit chains.
- **Verified Cleanup** — Stops only verified Obveri-owned resources without ever killing unknown user work.
- **Cross-Platform** — Native Windows Job Objects & macOS/Linux POSIX process-group broker.

### Featured Repository

| Project | Description |
| :--- | :--- |
| [**Obveri/obveri**](https://github.com/Obveri/obveri) | Core CLI, SQLite continuity registry, admission preflight engine, POSIX/Windows broker, and Evidence Cockpit UI. |

---

<p align="center">
  <sub>Built with evidence, not guesswork &middot; <a href="https://obveri.com">obveri.com</a></sub>
</p>
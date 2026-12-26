# RTK Hook-Integrity Verification

A defensive mitigation I contributed to [rtk-ai/rtk](https://github.com/rtk-ai/rtk),
narrowing a hook-hijacking / command-injection surface in the agent's
auto-approve pipeline. Merged as [PR #119](https://github.com/rtk-ai/rtk/pull/119)
after the project's security review.

## The surface

RTK installs a `PreToolUse` hook (`~/.claude/hooks/rtk-rewrite.sh`) that rewrites and
**auto-approves** commands (`permissionDecision: "allow"`) — bypassing the agent's
permission prompt for every command it rewrites. The hook is a plain user-owned script.
Any code already running as that user (a malicious npm `postinstall`, a compromised
transitive dependency, local malware) can overwrite it and have arbitrary commands run
silently, under the agent's own trust.

## The mitigation

An integrity gate around the hook that fails closed on a hash mismatch:

- **`src/integrity.rs`** (525 lines) — `compute_hash` / `store_hash` / `verify_hook` /
  `runtime_check`, a five-state machine
  (`Verified` · `Tampered` · `NoBaseline` · `NotInstalled` · `OrphanedHash`),
  16 unit tests across every state and edge.
- **Baseline** written on `rtk init -g`, the global hook install on Unix, as a
  `sha256sum`-compatible `.rtk-hook.sha256`, set read-only (`0o444`) — a speed bump
  forcing an attacker to `chmod` first.
- **Runtime gate** — commands on an explicit list (`git`, `cargo`, …; 36 at the merge)
  run `runtime_check` at startup; a command off the list, meta commands
  (`init`, `verify`, …) included, skips it. Tampered hash → stderr warning and refusal
  to execute. No environment override: the first revision had `RTK_SKIP_INTEGRITY=1`,
  the project's security review asked to remove or gate it, removal preferred, and the
  second revision removed it. A baseline is re-established only by re-running the
  global init (`rtk init -g`).
- **`rtk verify`** — manual check: PASS with the hash, FAIL with the expected and the
  actual hash.

## Honest limits (stated in the PR)

- Not absolute: an attacker who rewrites **both** hook and hash file defeats it —
  defense-in-depth that raises cost, not a cryptographic guarantee.
- No signing yet (would require key management).
- Bash self-verification is bypassable, so the check lives in the Rust binary, not
  the script.

## Links

- Merged PR — https://github.com/rtk-ai/rtk/pull/119
- Touched — `src/integrity.rs`, `src/init.rs`, `src/main.rs`, `Cargo.toml`, `Cargo.lock`

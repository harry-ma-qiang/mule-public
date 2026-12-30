---
name: mule-preview-0.1
description: >-
  Load when operating a Mule Preview 0.1 node (ARM64 Linux 6.7+), verifying release
  binaries, managing the 30-day local PKI signing key, installing or calling plugins
  (db, http, rbac, web), storing secrets with mule-sketch-pack vault, editing
  policy.json grants, writing or upgrading a Rust plugin from mule plugin new,
  diagnosing refusals, or upgrading and rolling back mule.
---

# Mule Preview 0.1 — AI Skill

Paste the block below into `AGENTS.md` or your AI assistant's instructions file (replace `<path-to>/mule-skill.md` with the path where you keep this file):

```markdown
## Mule Preview 0.1
Mule is a local sandboxed plugin runtime (`mule`, `mule-starter`, `mule-sketch-pack`) on this machine.
Use it when starting or inspecting a local Mule node, installing or calling plugins, managing `policy.json` grants, storing secrets with `vault`, or building a custom plugin from `mule plugin new`.
Hard rules (never break):
1. Never print, log, pass on a command line, or store a bearer key, token, internal node capability file, or secret value.
2. Never widen a `policy.json` grant or plugin profile (`strict` -> `tools`, extra TCP ports) on your own; ask the person first.
3. Never treat an unsure outcome (`unsure`, `reply-unknown`, `reload-unknown`, `restart-unknown`, `not-durable-yet`, `disk-maybe`) as "did not run"; inspect live state before retrying any write.
4. Never delete a node directory or `s-state` directory without explicit confirmation from the person.
5. Never run Mule as `root` (uid `0`) or uid `65534` (`nobody`).
6. Ask the person first, each time, before you: install, replace or stop a plugin; delete or rotate a vault secret; make a call that overwrites or deletes data; make a new signing key or sign a program; stage, apply or roll back `mule`; stop the node.
Full commands, expected outputs, refusal table, and limits: read `<path-to>/mule-skill.md` before running Mule commands.
```

## Hard Rules

1. **No secret leaks:** Never print, log, echo, pass in command arguments, or store a bearer key, token, internal node capability file, or secret value.
2. **No silent privilege widening:** Never add or widen a `policy.json` grant, switch a plugin from `strict` to `tools`, or add `--tcp-listen` / `--tcp-port` flags without asking the person first.
3. **Never assume "may have run" means "did not run":** On `mule call unsure`, `reply-unknown`, `reload-unknown`, `restart-unknown`, `not-durable-yet`, or `disk-maybe`, inspect live state (`mule plugin list`, `mule-starter status`, `vault list`, or a read query) before retrying any write.
4. **No unconfirmed deletion:** Never delete a node root (`$NODE_DIR`), `s-state` directory, or PKI keystore without explicit confirmation from the person.
5. **No `root` or `nobody`:** Never run `mule`, `mule-starter`, or `mule-sketch-pack` as `root` (uid `0`) or uid `65534` (`nobody`). Use a dedicated non-root user (including inside VMs or containers).
6. **Ask before you change what runs or what is stored:** Ask the person first, each time, before you install, replace or stop a plugin (also a `strict` one); delete or rotate a vault secret; make a `mule call` that overwrites or deletes data (for example SQL with `DROP`, `DELETE` or `UPDATE`); make a new signing key or sign a program; `stage`, `apply` or `rollback` a version of `mule`; or stop the node. Calls of the owner are not limited by `policy.json`. Name the exact program, its path and its SHA-256 when you ask about a program. A yes counts for that one action.

## 1. Install and Verify Checksums

Release 0.1 ships three static `aarch64-unknown-linux-musl` binaries (`mule`, `mule-starter`, `mule-sketch-pack`), plus `LICENSE`, `THIRD-PARTY-LICENSES`, `README.md`, this file, and `SUMS`. Keep `mule` and `mule-starter` in the same folder because `mule init` copies the sibling `mule-starter`. The status and HTTP helpers below require `jq` and `curl`.

```bash
sha256sum -c SUMS
chmod +x mule mule-starter mule-sketch-pack
export PATH="$PWD:$PATH"
```

Expected output: `sha256sum -c SUMS` prints `<file>: OK` for every listed entry and exits `0`.

## 2. Local Signing Key (PKI) and 30-Day Lifetime

`mule init` signs the node payload and launch arguments with a local machine signing key. The key lifetime defaults to (and cannot exceed) **30 days**. A running node keeps running past expiry, but will not start again after a stop, crash, or reboot until renewed.

```bash
mule pki status || mule pki init --scope machine
```

Expected output:
- Existing live key (`mule pki status`, exit `0`): `key <kid> role=current scope=machine created=<ts> not_after=<ts> days_left=<n> expired=no mode_safe=yes host=match` (prints a `warning: ... rotate: mule pki init --new` line near expiry; exits `1` if expired).
- New key (`mule pki init --scope machine`, exit `0`): `created kid=<kid> fingerprint=<hex> not_after=<ts> (<rfc3339>)`.

To renew a key before or after expiry for an existing node at `$NODE_DIR` (**ask the person first**):

**Stop the node first, renew, then start it.** The supervisor reads the trust list only when it starts. If you renew beside a running node, that node does not start again after its next crash, upgrade or rollback (`cannot_start`, `bad args_sig`); `stop` and `start` cure it, and no data is lost. All nodes of the same Linux user share this key: do the same for each of them.

```bash
"$NODE_DIR/bin/mule-starter" stop
for i in $(seq 30); do "$NODE_DIR/bin/mule-starter" status 2>/dev/null | grep -q '"state":"stopped"' && break; sleep 1; done
umask 077
mule pki init --scope machine --new
mule pki export --format trust > "$NODE_DIR/bin/trust.pub.new" && mv -f "$NODE_DIR/bin/trust.pub.new" "$NODE_DIR/bin/trust.pub"
for V in $(ls "$NODE_DIR/versions"); do
  BIN="$NODE_DIR/versions/$V/mule"
  if grep -q "\"sha256\":\"$(sha256sum < "$BIN" | cut -d' ' -f1)\"" "$BIN.binrel"; then
    FLOOR="$(grep -o '"floor":"[^"]*"' "$BIN.binrel" | cut -d'"' -f4)"
    mule pki sign binrel --bin "$BIN" --floor "$FLOOR" --out "$BIN.binrel"
  else
    echo "NOT SIGNED: $BIN is not the file that was signed before"
  fi
done
mule pki sign args --path mule --out "$NODE_DIR/bin/target.json" -- node --config "$NODE_DIR/node/node.json"
"$NODE_DIR/bin/mule-starter" start
```

Expected output: the answer of `stop`, `created kid=...`, `signed kid=<kid> out=...` for each version and for `target.json` (exit `0`), then `{"want":"running"}`. Confirm `"phase":"ready"` with `status`.

## 3. Node Init, Start, Status, and Stop

Create an empty private `0700` root, initialize the node, and start the detached supervisor via `"$NODE_DIR/bin/mule-starter" start` (never use bare `mule-starter` from `$PATH`—it looks for `install.json` beside its own binary—and never use `&`, which dies with the shell):

```bash
NODE_DIR="$(readlink -f "$HOME")/mule-node"   # a folder that stays; for a short trial: "$(readlink -f "$(mktemp -d)")", often gone after a reboot
mkdir -m 0700 "$NODE_DIR"
mule init --root "$NODE_DIR"
"$NODE_DIR/bin/mule-starter" start
C="$NODE_DIR/node/node.json"
for i in $(seq 60); do grep -q '"phase":"ready"' "$NODE_DIR/node/run/node.json" 2>/dev/null && break; sleep 1; done
"$NODE_DIR/bin/mule-starter" status
```

Expected output:
- `mule init --root`: `init root=<path> version=<ver> kid=<kid> trust_kids=<n>` (exit `0`).
- `mule-starter start`: `{"want":"running"}` (exit `0`).
- `mule-starter status`: JSON (`"schema":"status/1.3"`) showing `"state":"running"`, `"phase":"ready"`, `"version":"<ver>"`, `"plugins_held":0`, `"bad":[]`.
- A node does not start by itself after a reboot of the machine: run `start` again.
- Live node PID: `jq -r '.main_pid' "$NODE_DIR/run/starter.json"` returns the numeric PID of the supervised `mule node` process.

Stop the node and confirm shutdown:

```bash
"$NODE_DIR/bin/mule-starter" stop
"$NODE_DIR/bin/mule-starter" status
```

Expected output: `stop` prints ``{"says":"stop ordered, pid <pid> ends it; see the end with `mule-starter status`","want":"stopped"}`` (or `"says":"nothing runs"`). Wait until `status` shows `"state":"stopped"`. Use `"$NODE_DIR/bin/mule-starter" --check` to verify which version would start without starting it, and `retry` to request a fresh attempt after fixing a `cannot_start` cause.

## 4. Plugin Install, List, Stop, and Start

`mule-sketch-pack` provides four plugin roles (`db`, `http`, `rbac`, `web`) plus the `vault` CLI tool. `rbac` keeps names with tokens and roles for calls that come in through `http`; the demo does without it, and this release has no walkthrough for it. Check bundled roles with `mule-sketch-pack --roles` (prints `mule-pack/1 sketch ...`, one `role <name> <sha256>` line each, and `end`).

Generate manifests and install a `strict` (default, no extra ports) plugin such as `db`:

```bash
PACK="$(command -v mule-sketch-pack)"
"$PACK" manifest db > "$NODE_DIR/db.yaml"
mule plugin install --config "$C" --manifest "$NODE_DIR/db.yaml" "$PACK"
```

Expected output: `installed kind=db sha256=<hex> exec=<name> row=db state=active epoch=1` (exit `0`).

Network plugins (`http`, `web`) need a private `0700` state folder `<root>/node/run/s-state/<id>`, their settings JSON, and `--profile tools` with explicit ports (**ask the person before widening to `tools` or adding ports**; avoid a fixed `web` `api_port` on a shared machine, see §11):

```bash
"$PACK" manifest http db@1 > "$NODE_DIR/http.yaml"
"$PACK" manifest web > "$NODE_DIR/web.yaml"
umask 077
mkdir -p -m 0700 "$NODE_DIR/node/run/s-state/http" "$NODE_DIR/node/run/s-state/web"
echo '{"port": 18081, "origins": ["http://localhost:18080"]}' > "$NODE_DIR/node/run/s-state/http/http.json"
mule plugin install --config "$C" --profile tools --tcp-listen 18081 --manifest "$NODE_DIR/http.yaml" "$PACK"
echo '{"port": 18080, "api_port": 18081, "browser": "http://localhost:18080"}' > "$NODE_DIR/node/run/s-state/web/web.json"
mule plugin install --config "$C" --profile tools --tcp-listen 18080 --tcp-port 18081 --manifest "$NODE_DIR/web.yaml" "$PACK"
```

Expected output: one `installed kind=<id> ... state=active epoch=1` line per install. On reinstall or upgrade of an existing non-`strict` (`tools`) plugin, you must pass `--profile` explicitly (`strict` or `tools`) or install refuses with `profile-restate`.

List, stop, and start plugins (entries marked `system=yes` cannot be stopped):

```bash
mule plugin list --config "$C"
mule plugin stop --config "$C" db
mule plugin start --config "$C" db
```

Expected output:
- `list`: one line per plugin: `plugin id=<id> state=active epoch=<n> provides=<list> system=<yes|no>` (adds `why=... last=... exit=... retry_s=... waits=... crashes=...` when held or waiting).
- `stop`: `stopped id=db state=gone durable=true` (exit `0`).
- `start`: `started id=db state=active epoch=<n>` (exit `0`, adds `was=quarantined` if recovering from quarantine).

## 5. Grants in `policy.json`

Peer calls between plugins are denied by default. Mule applies `<root>/node/cfg/policy.json` changes immediately without a restart and fails closed (deny-all) on any read, permission, JSON, or schema error.

- File mode must be `0600`.
- Write via a temporary file and atomic `mv -f` so Mule never reads a partial file.
- List exact `principal` instance IDs and exact `<iface>@<major>` names (no wildcards or prefixes).
- Ask the person before adding or widening any grant, and never grant administrative or state-management interfaces to `http`.

```bash
umask 077
cat > "$NODE_DIR/node/cfg/policy.json.new" <<'JSON'
{"schema":"mule.policy/1","grants":[{"principal":"http","allow":["db@1"]}]}
JSON
mv -f "$NODE_DIR/node/cfg/policy.json.new" "$NODE_DIR/node/cfg/policy.json"
```

Expected result: exit `0`, file mode `-rw-------`, and the granted peer calls succeed immediately without restarting the node.

## 6. Calling Plugins (`mule call`)

Call any active plugin interface as the node owner (omit `<json>` to send `{}`; optionally pass `--expected-epoch <n>` to fence against restarts):

```bash
mule call --config "$C" db@1 make '{"store":"todo"}'
mule call --config "$C" db@1 run '{"store":"todo","sql":"CREATE TABLE item(id TEXT PRIMARY KEY, title TEXT NOT NULL) STRICT"}'
mule call --config "$C" db@1 run '{"store":"todo","sql":"SELECT id, title FROM item ORDER BY id"}'
```

Expected output: one canonical JSON line on stdout with `epoch`, `output`, and `provider`, e.g. `{"epoch":1,"output":{"changed":0,"cols":["id","title"],"more":false,"ok":true,"rows":[]},"provider":"db"}` (exit `0`).

Browser login: `mule call --config "$C" http-login@1 login '{"app":"<name>"}'` returns a one-time `#code=` link exchanged via `POST /v1/session` for a bearer key (never print the code or key; see `RELEASE-0.1.md` §2.4).

## 7. Using `vault` (Per-Role Secret Store Tool)

`vault` is a CLI subcommand of `mule-sketch-pack` (not an installed plugin). Its `<folder>` argument **must** be `<root>/node/run/s-state/<role>` (the parent directory must be named `s-state`, mode `0700`; any other path is refused with `no-role`).

**What it guards against, and what not:** the values in `vault.json` are encrypted, but `master.key` lies in the same folder. That helps if `vault.json` alone gets out. It does not help against a program of the same Linux user, nor if the whole folder is copied, as in a full backup. Names: capital letters, digits and `_`, first a letter. If `list` shows an entry as damaged, tell the person: the value must be stored again.

**Never pass a secret value in command arguments.** `put` and `rotate` read the value from `--file <path>` (a `0600` file provided by the person), standard input pipe, or a hidden terminal prompt (omit `--file`). Every verb also supports `--json`.

```bash
umask 077
mkdir -p -m 0700 "$NODE_DIR/node/run/s-state/my-plugin"
mule-sketch-pack vault put "$NODE_DIR/node/run/s-state/my-plugin" API_KEY --file <secret-file>
mule-sketch-pack vault list "$NODE_DIR/node/run/s-state/my-plugin"
mule-sketch-pack vault rotate "$NODE_DIR/node/run/s-state/my-plugin" API_KEY --file <new-secret-file>
mule-sketch-pack vault delete "$NODE_DIR/node/run/s-state/my-plugin" API_KEY
```

Expected output:
- `put` / `rotate`: `<N> bytes stored for my-plugin` (exit `0`, value is never printed).
- `list`: `<NAME>  since YYYY-MM-DD  ok` (metadata only, never secret values).
- `delete`: `API_KEY of my-plugin is gone` (exit `0`).

## 8. Write, Build, Install, and Upgrade a Custom Plugin (MIT SDK)

`mule` carries the MIT-licensed Rust plugin SDK. Building requires Rust (`cargo`, tested with 1.99), a C linker (`cc`), and one-time crate download (`cargo fetch --locked`; without internet, run `mkdir -p .cargo && cargo vendor --locked > .cargo/config.toml` inside `my-plugin` on a machine with those crates, then copy the whole folder).

```bash
mule plugin new my-plugin
cd my-plugin
cargo fetch --locked
cargo build --release --locked --offline
```

Expected output:
- `mule plugin new`: `new plugin=my-plugin dir=<path>/my-plugin sdk=<path>/my-plugin/sdk/mule-sdk` (creates `Cargo.toml`, `Cargo.lock`, `plugin.yaml`, `src/main.rs`, and `sdk/`).
- `cargo build`: produces `target/release/my-plugin` implementing `my-plugin@1` with ops `ping` and `api.list`.

Install and test:

```bash
mule plugin install --config "$C" --manifest plugin.yaml target/release/my-plugin
mule call --config "$C" my-plugin@1 ping '{}'
```

Expected output: `installed kind=my-plugin sha256=<hex> exec=<file> row=my-plugin state=active epoch=1`, then `{"epoch":1,"output":{},"provider":"my-plugin"}`.

To upgrade in place after editing `src/main.rs`, rebuild and install it again (`--profile` must be given if the installed one is not `strict`; giving it always is safe):

```bash
cargo build --release --locked --offline
mule plugin install --config "$C" --profile strict --manifest plugin.yaml target/release/my-plugin
```

Expected output: `installed kind=my-plugin ... state=active epoch=2` (replaces the old binary and bumps `epoch`).

## 9. Reading Refusals and Exit Codes

| Signal / Code | Meaning | What to do | What NEVER to do |
|---|---|---|---|
| `mule call unsure` (`why=no-whole-answer` / `provider` / `bad-reply`, exit `1`) | Request reached the node or provider, but no complete reply arrived. | Inspect live state (read query or `mule plugin list`) before retrying writes. | Never assume the write did not run and blindly retry. |
| `mule call unsure` for a service that is not there | The same answer also comes when no plugin provides `<iface>@<major>`. | Look for the name under `provides=` in `mule plugin list`. If it is missing there, nothing has run. | Never search for a change that cannot exist, and never install something to make the name appear. |
| `reply-unknown` / `reload-unknown` / `restart-unknown` / `disk-maybe` (exit `1`) | Change or control call may already have taken effect on disk or in the live node. | Run `mule plugin list`, `mule-starter status`, or `vault list` to check real state. | Never retry blindly or delete files to "reset". |
| `not-durable-yet state=stopping` / `not-durable` / `not-gone` (exit `1`) | Stop was sent, but state durability or exit is not yet confirmed. | Poll `mule plugin list` until `state=gone`, then re-run `stop` only if still active. | Never `kill -9` or delete `s-state` while stopping. |
| `port-held` (exit `1`) | Loopback node port is held by another Linux user; nothing was sent. | Stop and tell the person; check who owns the port and restart on a clean node. | Never bypass loopback checks or share a node across users. |
| `cannot-tell` (exit `1`) | Could not verify peer UID (running as uid `65534` `nobody`, or missing `tcp_diag`); nothing was sent. | Switch to a dedicated non-root user (not `65534`) on Linux 6.7+ with `tcp_diag`. | Never run as `root` or `65534` to work around it. |
| `code=denied` (exit `1`) | Local node credentials do not match the live node or belong to another user. | Check `mule-starter status` and verify `--config` points to the active node. | Never read, print, or copy internal files under `<root>/node/run/`. |
| `profile-restate` / `grant.port_taken` / `reserved-kind` (exit `1`) | Reinstall of a `tools` plugin omitted `--profile`, port collides with another listener, or target is a `system=yes` entry. | Pass `--profile` explicitly on reinstall, pick a free port (with person's approval), or leave `system=yes` entries running. | Never silently widen profile/ports or edit internal node files by hand. |
| Supervisor transient retry (`mule-starter status`) | Node refused startup on a transient safety or lock check; supervisor retries automatically. | Run `mule-starter status` and inspect any `.err` log under `<root>/node/run/` if retries persist. | Never delete lock files under `<root>/` or force a downgrade. |
| `mule` exit `78` (`kind=usage`) | Bad CLI flags, missing `--config`, bad JSON, or invalid `<iface>@<major>` target. | Fix the command syntax (`mule <verb> --help`) and rerun. | Never pass secrets in argv while debugging flags. |
| `mule-starter` exit `1`/`2`/`3`/`4` or `state=cannot_start` | `1` refused / `cannot_start` (or bad-marked version), `2` bad verb/usage, `3` bad version string, `4` I/O/timeout/external. | Run `mule-starter status` and look for the reason in `tried` of `$NODE_DIR/run/starter.json` and in the last lines of `$NODE_DIR/run/starter.out`; fix the root cause (e.g. expired PKI key), then run `start` or `retry`. | Never edit internal supervisor files under `<root>/` by hand or clear bad records without fixing the cause. |

### Where to Look When Something Fails

- `"$NODE_DIR/bin/mule-starter" status` — supervisor `state`, `phase`, `plugins_held`, and `bad`. It often does not say why.
- `mule plugin list --config "$C"` — per-plugin `state`, `why`, `last`, `exit`, `retry_s`, `waits`, and `crashes`.
- `"$NODE_DIR/run/starter.out"` — what the supervisor did, line by line. For a reason such as an ended key or a bad signature look at `tried` in `$NODE_DIR/run/starter.json`; here it can say only `reason=other`.
- `"$NODE_DIR/node/run/kernel.err"` and `"$NODE_DIR/node/run/launcher-host.err"` — node and plugin-start stderr logs (rotated `.1`..`.4`).

## 10. Node Upgrade and Rollback (`mule-starter`)

Place a new `mule` binary under `<root>/versions/<new_ver>/mule` (`0700` dir, `0500` binary), sign it with your live PKI key, stage, and apply. Signing means that this node trusts the program: **ask the person first**, with its path and SHA-256.

```bash
NEW_VER="0.1.1"
umask 077
mkdir -p -m 0700 "$NODE_DIR/versions/$NEW_VER"
install -m 0500 /path/to/new/mule "$NODE_DIR/versions/$NEW_VER/mule"
mule pki sign binrel --bin "$NODE_DIR/versions/$NEW_VER/mule" --out "$NODE_DIR/versions/$NEW_VER/mule.binrel"
"$NODE_DIR/bin/mule-starter" stage "$NEW_VER"
"$NODE_DIR/bin/mule-starter" apply
```

Expected output:
- `sign binrel`: `signed kid=<kid> out=.../versions/<new_ver>/mule.binrel` (`<new_ver>` is read from the parent folder name).
- `stage`: JSON output showing `"staged":"<new_ver>"` (exit `0`).
- `apply`: `{"from":"<old_ver>","to":"<new_ver>"}` (exit `0`). The running supervisor restarts the node onto `<new_ver>`. Confirm with `"$NODE_DIR/bin/mule-starter" status`.

To revert to the previous version:

```bash
"$NODE_DIR/bin/mule-starter" rollback
```

Expected output: `{"from":"<new_ver>","to":"<old_ver>"}` (exit `0`); supervisor restarts onto `<old_ver>`.

## 11. Known Limits (Preview 0.1)

- **Preview software:** Do not store important or irreplaceable data.
- **Platform:** 64-bit ARM Linux (`aarch64`) static binaries only.
- **Kernel:** Linux 6.7+ with Landlock and `tcp_diag` (`NETLINK_SOCK_DIAG`). Older kernels refuse to start.
- **User account:** Dedicated non-root user only (including inside VMs or containers); never `root` (uid `0`) or uid `65534` (`nobody`).
- **Same-user boundary:** Another Linux user cannot receive keys or tokens on `127.0.0.1` (apart from the fixed `web` `api_port` case below). Unwalled programs running under your **same** Linux user share file permissions and `127.0.0.1`, and below Landlock ABI 9 walled plugins can still reach path-based Unix sockets. Run Mule under a dedicated user and install only trusted plugins.
- **Fixed `web` `api_port`:** When `web` is configured with a fixed `api_port` and `http` is down, forwarded bearer tokens could reach another local listener on a shared machine. Run Mule on its own machine or under a dedicated user, and avoid a fixed `api_port` on a shared host.
- **Signing key:** 30-day maximum lifetime; renew with the node stopped (§2).
- **Outbound ports:** `--tcp-port <n>` under `--profile tools` allows outbound TCP to port `<n>` on any host.

## 12. Clean Removal

1. Stop the node and verify it is down:
   ```bash
   "$NODE_DIR/bin/mule-starter" stop
   "$NODE_DIR/bin/mule-starter" status
   ```
   Wait until `status` prints `"state":"stopped"`. Check that any PID previously in `"$NODE_DIR/run/starter.json"` (`.pid` and `.main_pid`) is no longer running (`ps -p <pid>` exits non-zero).
2. **Ask the person for explicit confirmation** before deleting `"$NODE_DIR"` (`rm -rf "$NODE_DIR"`). Never delete the local PKI keystore unless explicitly asked.

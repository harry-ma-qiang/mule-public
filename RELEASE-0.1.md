# Mule Preview 0.1 (ARM64 Linux, Static Binaries)

Preview release of the Mule core and starter plugin pack for 64-bit ARM Linux (`aarch64-unknown-linux-musl`).

## Files in This Release

| File | Role |
|---|---|
| `mule` | Node, kernel, CLI, and `mule plugin new` starter kit generator |
| `mule-starter` | Signed supervisor that starts, watches, upgrades, and rolls back `mule` |
| `mule-sketch-pack` | Plugin pack providing plugins `http`, `rbac`, `db`, `web`, and CLI tool `vault` |
| `LICENSE` | Mule Binary License 1.0 (with MIT exception for the plugin SDK written by `mule plugin new`) |
| `THIRD-PARTY-LICENSES` | License list of third-party open-source crates compiled into these binaries |
| `README.md` | Release 0.1 guide and ten-minute demo (this text; `RELEASE-0.1.md` in the repository) |
| `mule-skill.md` | Skill file for AI coding agents |
| `SUMS` | SHA-256 checksums for this release folder |

## Requirements and Known Limits

- **Preview software:** Do not use this release for important or irreplaceable data.
- **Platform:** 64-bit ARM Linux only (`aarch64`). All three binaries are statically linked (no glibc dependency).
- **Kernel:** Linux 6.7 or later with Landlock and `tcp_diag` (`NETLINK_SOCK_DIAG`) enabled. On an older kernel, `mule` refuses to start and says why.
- **User account:** Do not run as uid `65534` (`nobody`). Linux uses `65534` as the user-namespace overflow uid, so Mule refuses to send keys or tokens (`cannot-tell`).
- **Same-user boundary:** Walled plugins cannot read `<node>/node/cfg/policy.json` or receive other plugins' call tokens, and another user on the same machine cannot receive keys or tokens on `127.0.0.1`, apart from the fixed `web` `api_port` case below. However, unwalled programs running under your **same Linux user** share your file permissions and can listen on `127.0.0.1`. Below Landlock ABI 9, a walled plugin can still reach Unix sockets with a path (such as user systemd or tmux sockets). Run Mule under a dedicated user without extra services, and install only plugins you trust.
- **Signing key lifetime:** The local machine signing key lasts 30 days. A running node keeps running after expiry, but will not start again after a stop, crash, or reboot until you renew the key (section 4).
- **HTTP/web ports:** Fixed ports in `http.json` / `web.json` require `--profile tools` with `--tcp-listen` / `--tcp-port` on each `mule plugin install`. `--tcp-port` allows outbound TCP to that port number on any host. When `web` forwards requests to a fixed local `api_port` on a shared machine, another same-user program (or another local user if `http` is down and its port is free) could listen on that port and receive forwarded credentials. Run Mule on its own machine or under a dedicated user, and avoid configuring a fixed `api_port` on a shared host.

## 1. Verify Checksums

```bash
sha256sum -c SUMS
chmod +x mule mule-starter mule-sketch-pack
export PATH="$PWD:$PATH"
```

Keep `mule` and `mule-starter` in the same folder: `mule init` copies the `mule-starter` next to `mule`. Always run supervisor commands via `"$NODE_DIR/bin/mule-starter"` (not bare `mule-starter` from `$PATH`), because `mule-starter` finds its node next to its own binary.

## 2. Ten-Minute Demo: A Page With a List Kept Across a Crash

This walkthrough uses only the three binaries in this folder plus `curl` and `jq`.

### 2.1 Start a node

```bash
mule pki status || mule pki init --scope machine
NODE_DIR="$(readlink -f "$(mktemp -d)")"
mule init --root "$NODE_DIR"
"$NODE_DIR/bin/mule-starter" start
C="$NODE_DIR/node/node.json"
for i in $(seq 60); do grep -q '"phase":"ready"' "$NODE_DIR/node/run/node.json" 2>/dev/null && break; sleep 1; done
```

Use `start` rather than `&` so the supervisor stays up when a terminal closes.

### 2.2 Install `db`, `http`, and `web`

This demo configures `web` with a fixed `api_port` (`18081`), so do not run it on a shared machine.

```bash
PACK="$PWD/mule-sketch-pack"
"$PACK" manifest db > "$NODE_DIR/db.yaml"
"$PACK" manifest http db@1 > "$NODE_DIR/http.yaml"
"$PACK" manifest web > "$NODE_DIR/web.yaml"

mule plugin install --config "$C" --manifest "$NODE_DIR/db.yaml" "$PACK"

umask 077
mkdir -p -m 0700 "$NODE_DIR/node/run/s-state/http" "$NODE_DIR/node/run/s-state/web"
echo '{"port": 18081, "origins": ["http://localhost:18080"]}' > "$NODE_DIR/node/run/s-state/http/http.json"
mule plugin install --config "$C" --profile tools --tcp-listen 18081 --manifest "$NODE_DIR/http.yaml" "$PACK"

echo '{"port": 18080, "api_port": 18081, "browser": "http://localhost:18080"}' > "$NODE_DIR/node/run/s-state/web/web.json"
mule plugin install --config "$C" --profile tools --tcp-listen 18080 --tcp-port 18081 --manifest "$NODE_DIR/web.yaml" "$PACK"
```

Grant `http` access to `db@1` in `<root>/node/cfg/policy.json` (mode `0600`):

```bash
umask 077
cat > "$NODE_DIR/node/cfg/policy.json.new" <<'JSON'
{"schema":"mule.policy/1","grants":[{"principal":"http","allow":["db@1"]}]}
JSON
mv -f "$NODE_DIR/node/cfg/policy.json.new" "$NODE_DIR/node/cfg/policy.json"
```

### 2.3 Create the store and publish the page

```bash
mule call --config "$C" db@1 make '{"store":"todo"}'
mule call --config "$C" db@1 run '{"store":"todo","sql":"CREATE TABLE item(id TEXT PRIMARY KEY, title TEXT NOT NULL) STRICT"}'

APP="$NODE_DIR/node/run/s-state/web/apps/todo"
mkdir -p "$APP/v1"
cat > "$APP/v1/index.html" <<'HTML'
<!doctype html>
<meta charset="utf-8">
<title>Mule Todo</title>
<h1>Mule Todo</h1>
<form id="f"><input id="t" placeholder="New item"><button>Add</button></form>
<ul id="list"></ul>
<script type="module" src="app.js"></script>
HTML
cat > "$APP/v1/app.js" <<'JS'
import { call } from "/mule.js";
const list = document.getElementById("list");
async function load() {
  const r = await call("db@1", "run", { store: "todo", sql: "SELECT id, title FROM item ORDER BY id" });
  list.replaceChildren(...r.rows.map(([id, title]) => {
    const li = document.createElement("li"); li.textContent = `${id}: ${title}`; return li;
  }));
}
document.getElementById("f").addEventListener("submit", async (e) => {
  e.preventDefault();
  const title = document.getElementById("t").value.trim();
  if (!title) return;
  await call("db@1", "run", { store: "todo", sql: "INSERT INTO item VALUES($1,$2)", args: [`i${Date.now()}`, title] });
  document.getElementById("t").value = "";
  await load();
});
load();
JS
printf 'v1\n' > "$APP/current.new" && mv -f "$APP/current.new" "$APP/current"
```

### 2.4 Log in, add items, crash the node, and see the list survive

```bash
umask 077
CODE="$(mule call --config "$C" http-login@1 login '{"app":"todo"}' | jq -r '.output.link | split("#code=")[1] | split("&")[0]')"
printf 'Authorization: Bearer %s\nOrigin: http://localhost:18080\n' "$CODE" > "$NODE_DIR/code.headers"
curl -4 -fsS -H @"$NODE_DIR/code.headers" -X POST http://localhost:18080/v1/session \
  | jq -r '"Authorization: Bearer \(.key)\nOrigin: http://localhost:18080"' > "$NODE_DIR/key.headers"

curl -4 -fsS http://localhost:18080/apps/todo/ | grep -q '<h1>Mule Todo</h1>'
curl -4 -fsS -H @"$NODE_DIR/key.headers" -H 'Content-Type: application/json' -d '{"store":"todo","sql":"INSERT INTO item VALUES($1,$2)","args":["i1","buy milk"]}' http://localhost:18080/v1/db@1/run
curl -4 -fsS -H @"$NODE_DIR/key.headers" -H 'Content-Type: application/json' -d '{"store":"todo","sql":"INSERT INTO item VALUES($1,$2)","args":["i2","check backup"]}' http://localhost:18080/v1/db@1/run
```

Now crash the node process (simulating an abrupt crash):

```bash
NODE_PID="$(jq -r '.main_pid' "$NODE_DIR/run/starter.json")"
kill -9 "$NODE_PID"
```

Wait for `mule-starter` to restart the node and plugins, then log in again (sessions clear on restart) and read the list back:

```bash
for i in $(seq 60); do
  NEW_PID="$(jq -r '.main_pid // empty' "$NODE_DIR/run/starter.json" 2>/dev/null)"
  PHASE="$(jq -r '.phase // empty' "$NODE_DIR/node/run/node.json" 2>/dev/null)"
  [ -n "$NEW_PID" ] && [ "$NEW_PID" != "$NODE_PID" ] && [ "$PHASE" = "ready" ] && break
  sleep 1
done
for i in $(seq 60); do
  mule plugin list --config "$C" 2>/dev/null | grep -q 'id=db state=active' &&
  mule plugin list --config "$C" 2>/dev/null | grep -q 'id=http state=active' &&
  mule plugin list --config "$C" 2>/dev/null | grep -q 'id=web state=active' && break
  sleep 1
done

CODE2="$(mule call --config "$C" http-login@1 login '{"app":"todo"}' | jq -r '.output.link | split("#code=")[1] | split("&")[0]')"
printf 'Authorization: Bearer %s\nOrigin: http://localhost:18080\n' "$CODE2" > "$NODE_DIR/code.headers"
curl -4 -fsS -H @"$NODE_DIR/code.headers" -X POST http://localhost:18080/v1/session \
  | jq -r '"Authorization: Bearer \(.key)\nOrigin: http://localhost:18080"' > "$NODE_DIR/key.headers"
curl -4 -fsS -H @"$NODE_DIR/key.headers" -H 'Content-Type: application/json' -d '{"store":"todo","sql":"SELECT id,title FROM item ORDER BY id"}' http://localhost:18080/v1/db@1/run
```

The output still shows `[["i1","buy milk"],["i2","check backup"]]`.

### 2.5 Stop and clean up

Skip this step until after Section 3 if you want to install your custom plugin into the same running node.

```bash
"$NODE_DIR/bin/mule-starter" stop
for i in $(seq 30); do "$NODE_DIR/bin/mule-starter" status 2>/dev/null | grep -q '"state":"stopped"' && break; sleep 1; done
rm -rf "$NODE_DIR"
```

## 3. Write Your Own Plugin (MIT SDK)

`mule` carries the plugin SDK source code under the MIT license:

```bash
mule plugin new my-plugin
cd my-plugin
cargo fetch --locked
cargo build --release --locked --offline
```

Without internet, run `mkdir -p .cargo && cargo vendor --locked > .cargo/config.toml` inside `my-plugin` on a machine that has those crates, then copy the whole `my-plugin` folder and run `cargo build --release --locked --offline`.

Install and call the built plugin against a running node (either before Section 2.5 or after starting a node in Section 2.1, with `C="$NODE_DIR/node/node.json"`):

```bash
mule plugin install --config "$C" --manifest plugin.yaml target/release/my-plugin
mule call --config "$C" my-plugin@1 ping '{}'
```

Building a custom plugin requires Rust (tested with 1.99), a C linker (`cc`), and the crates in `my-plugin/Cargo.lock`.

## 4. Keep a Node: Folder, Reboot and the 30-Day Key

The demo makes its node with `mktemp -d`. On many systems `/tmp` is emptied at a reboot. For a node that is to stay, use a folder of its own, for example `NODE_DIR="$(readlink -f "$HOME")/mule-node"` (create it empty with `mkdir -m 0700`). A node does not start by itself after a reboot: run `"$NODE_DIR/bin/mule-starter" start` again.

Look at the key with `mule pki status` and renew it while some days are left. The same steps bring back a node whose key has ended. How to put in a newer `mule`, and how to go back: `mule-skill.md`, section 10.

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

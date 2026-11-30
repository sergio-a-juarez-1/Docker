# OpenClaw in Docker (Hardened Setup - Google Gemini API)

A self-hosted, least-privilege Docker setup for [OpenClaw](https://github.com/openclaw/openclaw) (`v2026.11.12+`) based on Ubuntu. This build packages Node.js 24, the OpenClaw runtime, and the GitHub CLI (`gh`) under a dedicated non-root user (`openclaw`, UID `1000`) with dropped Linux capabilities (`--cap-drop ALL`) and persistent local configuration.

Offloads AI inference to **Google AI Studio (`google/gemini-3.1-pro-preview`)** on the free tier so your local host only runs the lightweight Node.js Gateway with zero local GPU or model-weight memory load.

---

## Project Structure

```text
.
├── Dockerfile        # Custom Ubuntu + Node.js 24 + OpenClaw + GitHub CLI image
├── entrypoint.sh     # Lightweight startup script with V8 heap cap
├── openclaw.json     # OpenClaw configuration template
└── README.md         # Setup and deployment guide
```

---

## Step 1: Prepare `entrypoint.sh` & Build the Image

Use a lightweight `entrypoint.sh` that skips unused plugin installs on startup and sets a V8 heap cap so memory stays compact:

```bash
cat << 'EOF' > entrypoint.sh
#!/usr/bin/env bash
set -euo pipefail

# Ensure OpenClaw log/temp directories exist and are writable
mkdir -p /tmp/openclaw /home/openclaw/.openclaw

# Keep Node.js V8 heap compact on modest-RAM hosts
export NODE_OPTIONS="--max-old-space-size=256"

# Start the OpenClaw Gateway on LAN/host network
exec openclaw gateway run --bind lan --port 18789
EOF

chmod +x entrypoint.sh
docker build -t openclaw:local .
```

### What's Inside the Image:
* **Base OS:** `ubuntu:latest`
* **Runtime:** Node.js 24.x (via NodeSource)
* **CLI Tools:** `git`, `curl`, `bash`, `tree`, and GitHub CLI (`gh` v2.96.0)
* **User Security:** Runs as non-root user `openclaw` (UID `1000`) and installs OpenClaw with `--no-onboard` so no credentials are baked into image layers.

---

## Step 2: Set Up Local State & Host Permissions

OpenClaw `v2026.11.12+` enforces strict ownership and permission checks on `$OPENCLAW_STATE_DIR` (`/home/openclaw/.openclaw`). On Ubuntu systems where `umask 002` creates group-writable directories, remove group/world write permissions (`chmod -R go-w`) so the Gateway can create its temp workspace on startup:

```bash
mkdir -p ~/.openclaw ~/.openclaw/tmp-logs
cp openclaw.json ~/.openclaw/

# Ensure UID 1000 ownership and remove group/world write permissions
sudo chown -R 1000:1000 ~/.openclaw "$PWD"
chmod -R go-w ~/.openclaw
```

---

## Step 3: Generate Your Local Gateway Token & Start the Container

Generate a local authentication password (`$0`, generated locally via `openssl`) to protect your Web Control UI, then launch the container in the background:

```bash
export OPENCLAW_GATEWAY_TOKEN="$(openssl rand -hex 32)"
echo "Copy this Gateway Token: ${OPENCLAW_GATEWAY_TOKEN}"

docker run -d \
  --name openclaw \
  --restart unless-stopped \
  --memory="2g" \
  --memory-swap="3g" \
  -e OPENCLAW_GATEWAY_TOKEN=${OPENCLAW_GATEWAY_TOKEN} \
  --cap-drop ALL \
  -v "$PWD":/work \
  -v ~/.openclaw:/home/openclaw/.openclaw \
  -v ~/.openclaw/tmp-logs:/tmp/openclaw \
  -w /work \
  --net host \
  openclaw:local
```

### Security & Runtime Flags Explained
* **`--cap-drop ALL`**: Strips all Linux kernel capabilities, leaving zero elevated root privileges.
* **`--memory="2g" --memory-swap="3g"`**: Provides enough headroom for OpenClaw's 9 startup worker threads (~730 MB+ RSS peak) so Linux does not OOM-kill (`Exited 137`) the container during boot.
* **`--net host`**: Shares host networking so the Control UI is exposed on `127.0.0.1:18789`.
* **`-v ~/.openclaw:/home/openclaw/.openclaw`**: Persists `openclaw.json`, SQLite auth stores, memory, sessions, and custom skills.
* **`-v ~/.openclaw/tmp-logs:/tmp/openclaw`**: Provides a writable `/tmp/openclaw` directory for daily log files under `--cap-drop ALL`.
* **`-v "$PWD":/work`**: Mounts your current project directory into `/work`.

*(Note: If you copied an older `openclaw.json` template using legacy `agents.list` keys, run `docker exec -it openclaw openclaw doctor --fix` once to migrate it to the current schema.)*

---

## Step 4: Configure Google Gemini API (Free Tier)

1. **Get or Retrieve Your Free API Key:**
   * Visit [Google AI Studio API Keys](https://aistudio.google.com/apikey), sign in, and click **Create API key** (or copy your existing `AIza...` key—no credit card required for the free tier).

2. **Set the Primary Model & Bind Your Key to the `default` Agent:**
   Run these commands against your running container to enable Google Gemini, paste your `AIza...` key directly into the `default` agent's SQLite auth store, and restart:
   ```bash
   # 1. Set primary model to Google Gemini and enable the Google plugin
   docker exec openclaw openclaw config set agents.defaults.model.primary "google/gemini-3.1-pro-preview"
   docker exec openclaw openclaw config set plugins.entries.google.enabled true

   # 2. Paste your AIza... API key when prompted
   docker exec -it openclaw openclaw models auth paste-api-key --provider google --agent default

   # 3. Restart the container to load the new configuration
   docker restart openclaw
   ```

3. **Verify & Sync Your Config:**
   Wait ~25 seconds for startup to finish (`docker logs openclaw | tail -n 15`), confirm the active model, and optionally sync your updated config back to your repo folder:
   ```bash
   grep -A 4 '"model"' ~/.openclaw/openclaw.json
   cp ~/.openclaw/openclaw.json ./openclaw.json
   ```

---

## Step 5: Access the Control UI

1. Open your browser and navigate to the full URL **including port `18789`**:
   ```text
   http://127.0.0.1:18789/
   ```
2. Open **Settings** and paste your `OPENCLAW_GATEWAY_TOKEN` (or check `gateway.auth.token` inside `~/.openclaw/openclaw.json`) to authenticate.
3. Open the **Chat** tab to start interacting with your assistant. *(To share local Markdown or project files with OpenClaw, place them in your mounted project folder and ask OpenClaw to read `/work/<filename>`.)*

---

## Troubleshooting

| Symptom / Error | Cause | Fix |
| :--- | :--- | :--- |
| **`Exited (137)` / `Killed` on boot** | Container hit a tight `--memory` cap during runtime `npm` installs or across OpenClaw's 9 startup workers. | Remove unused `npm install` commands from `entrypoint.sh`, set `NODE_OPTIONS="--max-old-space-size=256"`, and use `--memory="2g" --memory-swap="3g"`. |
| **`Temp workspace ancestor "$OPENCLAW_STATE_DIR" is group/world writable`** | Ubuntu's `umask 002` created `~/.openclaw` with `g+w` permissions, which OpenClaw `v2026.11.12+` blocks. | Run `sudo chown -R 1000:1000 ~/.openclaw` and `chmod -R go-w ~/.openclaw`. |
| **`log file append failed; file=openclaw-YYYY-MM-DD.log`** | `/tmp/openclaw` was not writable by UID `1000` under `--cap-drop ALL`. | Create `~/.openclaw/tmp-logs` on the host and mount `-v ~/.openclaw/tmp-logs:/tmp/openclaw`. |
| **`No API key found for provider "google" (agentDir: .../agents/default/agent)`** | Key was saved under `main` instead of `"default"`, or `openclaw.json` still pointed to a local provider. | Run `openclaw config set agents.defaults.model.primary "google/gemini-3.1-pro-preview"` and `openclaw models auth paste-api-key --provider google --agent default`, then restart. |
| **`Connection refused` / `Gateway unreachable` at `http://127.0.0.1`** | Missing port `:18789` or the container exited after startup. | Always include `:18789` (`http://127.0.0.1:18789/`) and verify the container is running with `docker ps`. |
| **`This Gateway expects its token`** | A static `gateway.auth.token` in `~/.openclaw/openclaw.json` overrode your shell's `OPENCLAW_GATEWAY_TOKEN` env var. | Copy the token from `gateway.auth.token` in `~/.openclaw/openclaw.json` or remove that line and restart the container. |

# OpenClaw in Docker (Hardened Setup with Free Google Gemini API)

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

## Step 3: Configure Google Gemini API (Free Tier)

1. **Generate a Free API Key:**
   * Visit [Google AI Studio](https://aistudio.google.com), sign in, and click **Get API key** (no credit card required for the free tier).

2. **Run Interactive Onboarding Inside a Temporary Container:**
   ```bash
   docker run -it --rm \
     --cap-drop ALL \
     -v ~/.openclaw:/home/openclaw/.openclaw \
     -v ~/.openclaw/tmp-logs:/tmp/openclaw \
     --entrypoint openclaw \
     openclaw:local onboard --classic
   ```
   * Select **Google** as the provider, choose **API key** (do **not** select `Keep current config`), paste your key, and explicitly set your default model to `google/gemini-3.1-pro-preview`.

3. **Bind Your API Key to the `default` Agent:**
   Because `openclaw.json` defines `"default"` as the agent ID (`agents.entries.default`) while `onboard` saves credentials to `"main"`, register your key directly for `--agent default`:
   ```bash
   docker run -it --rm \
     --cap-drop ALL \
     -v ~/.openclaw:/home/openclaw/.openclaw \
     -v ~/.openclaw/tmp-logs:/tmp/openclaw \
     --entrypoint openclaw \
     openclaw:local models auth paste-api-key --provider google --agent default
   ```

---

## Step 4: Generate Your Local Gateway Token

Generate a local authentication password (`$0`, generated locally via `openssl`) to protect your Web Control UI:

```bash
export OPENCLAW_GATEWAY_TOKEN="$(openssl rand -hex 32)"
echo "Copy this Gateway Token: ${OPENCLAW_GATEWAY_TOKEN}"
```

*(Note: If `openclaw onboard` wrote a static `"token"` field inside `gateway.auth` in `~/.openclaw/openclaw.json`, that config value takes precedence over `OPENCLAW_GATEWAY_TOKEN`. Check with `grep -A 5 '"auth"' ~/.openclaw/openclaw.json`.)*

---

## Step 5: Run the Container

### Security & Runtime Flags Explained
* **`--cap-drop ALL`**: Strips all Linux kernel capabilities, leaving zero elevated root privileges.
* **`--memory="2g" --memory-swap="3g"`**: Provides enough headroom for OpenClaw's 9 startup worker threads (~730 MB+ RSS peak) so Linux does not OOM-kill (`Exited 137`) the container during boot.
* **`--net host`**: Shares host networking so the Control UI is exposed on `127.0.0.1:18789`.
* **`-v ~/.openclaw:/home/openclaw/.openclaw`**: Persists `openclaw.json`, SQLite auth stores, memory, sessions, and custom skills.
* **`-v ~/.openclaw/tmp-logs:/tmp/openclaw`**: Provides a writable `/tmp/openclaw` directory for daily log files under `--cap-drop ALL`.
* **`-v "$PWD":/work`**: Mounts your current project directory into `/work`.

### Start in the Background (Persistent Production / HomeLab)
```bash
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

Wait ~25 seconds for startup to finish (`docker logs openclaw | tail -n 15`), and optionally sync your migrated config back to your repo folder:
```bash
cp ~/.openclaw/openclaw.json ./openclaw.json
```

---

## Step 6: Access the Control UI

1. Open your browser and navigate to the full URL **including port `18789`**:
   ```text
   http://127.0.0.1:18789/
   ```
2. Open **Settings** and paste your `OPENCLAW_GATEWAY_TOKEN` (or the token stored in `gateway.auth.token` inside `~/.openclaw/openclaw.json`) to authenticate.
3. Open the **Chat** tab to start interacting with your assistant.

---

## Troubleshooting

| Symptom / Error | Cause | Fix |
| :--- | :--- | :--- |
| **`Exited (137)` / `Killed` on boot** | Container hit a tight `--memory` cap during runtime `npm` installs or across OpenClaw's 9 startup workers. | Remove unused `npm install` commands from `entrypoint.sh`, set `NODE_OPTIONS="--max-old-space-size=256"`, and use `--memory="2g" --memory-swap="3g"`. |
| **`Temp workspace ancestor "$OPENCLAW_STATE_DIR" is group/world writable`** | Ubuntu's `umask 002` created `~/.openclaw` with `g+w` permissions, which OpenClaw `v2026.11.12+` blocks. | Run `sudo chown -R 1000:1000 ~/.openclaw` and `chmod -R go-w ~/.openclaw`. |
| **`log file append failed; file=openclaw-YYYY-MM-DD.log`** | `/tmp/openclaw` was not writable by UID `1000` under `--cap-drop ALL`. | Create `~/.openclaw/tmp-logs` on the host and mount `-v ~/.openclaw/tmp-logs:/tmp/openclaw`. |
| **`No API key found for provider "google" (agentDir: .../agents/default/agent)`** | `onboard` saved the key under the `main` agent while `openclaw.json` uses `"default"`. | Run `openclaw models auth paste-api-key --provider google --agent default` inside a temporary container. |
| **`Connection refused` at `http://127.0.0.1`** | Missing port `:18789` or the container exited after startup. | Always include `:18789` (`http://127.0.0.1:18789/`) and verify the container is running with `docker ps`. |
| **`This Gateway expects its token`** | `onboard` saved a static `gateway.auth.token` in `~/.openclaw/openclaw.json` overriding your env var. | Copy the token from `gateway.auth.token` in `~/.openclaw/openclaw.json` or remove that line and restart the container. |

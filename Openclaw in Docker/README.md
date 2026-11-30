# OpenClaw in Docker (Hardened HomeLab Setup)

A self-hosted, least-privilege Docker setup for [OpenClaw](https://github.com/openclaw/openclaw) based on Ubuntu. This build packages Node.js 24, the OpenClaw runtime, and the GitHub CLI (`gh`) under a dedicated non-root user (`openclaw`) with dropped Linux capabilities (`--cap-drop ALL`) and persistent local configuration.

---

## Project Structure

```text
.
├── dockerfile        # Custom Ubuntu + Node.js 24 + OpenClaw + GitHub CLI image
├── entrypoint.sh     # Bootstraps plugins and starts the Gateway on LAN
├── openclaw.json     # Base OpenClaw configuration template
└── README.md         # Setup and deployment guide
```

---

## Step 1: Build the Custom Docker Image

Build the image from the project root directory (pass `-f dockerfile` if the file is lowercase):

```bash
docker build -f dockerfile -t aimvector/openclaw .
```

### What's Inside the Image:
* **Base OS:** `ubuntu:latest`
* **Runtime:** Node.js 24.x (via NodeSource)
* **CLI Tools:** `git`, `curl`, `bash`, `tree`, and GitHub CLI (`gh` v2.96.0)
* **User Security:** Renames the default `ubuntu` user (UID 1000) to `openclaw` and installs OpenClaw with `--no-onboard` so no credentials are baked into image layers.

---

## Step 2: Configure OpenClaw (Without Gemini)

Create the persistent state directory on your host machine:

```bash
mkdir -p ~/.openclaw
```

You have **two options** to set up `~/.openclaw/openclaw.json`:

### Option A: Generate a Fresh Config via Interactive Onboarding (Recommended)
Run a temporary container overriding the entrypoint to `bash`, then use OpenClaw's built-in wizard to select your preferred AI provider (Anthropic, OpenAI, OpenRouter, Ollama, etc.) and messaging channels:

```bash
docker run -it --rm \
  -v ~/.openclaw:/home/openclaw/.openclaw \
  --entrypoint bash \
  aimvector/openclaw
```

Inside the container shell, run:
```bash
openclaw onboard --classic
exit
```
*(This writes a clean, provider-specific `openclaw.json` directly into your host's `~/.openclaw/` folder.)*

### Option B: Use the Starter `openclaw.json` Template
Copy the included `openclaw.json` into `~/.openclaw/` and update the `"model"` and `"plugins"` sections to match your chosen provider (for example, Anthropic Claude or OpenAI instead of Google Gemini):

```bash
cp openclaw.json ~/.openclaw/
```

Example snippet for `~/.openclaw/openclaw.json` using Anthropic (disable `channels.discord` if you are not using a Discord bot):
```json
{
  "gateway": {
    "mode": "local",
    "bind": "loopback",
    "port": 18789,
    "auth": {
      "mode": "token"
    },
    "controlUi": {
      "enabled": true
    }
  },
  "agents": {
    "defaults": {
      "workspace": "~/.openclaw/workspace",
      "model": {
        "primary": "anthropic/claude-sonnet-4-5"
      }
    }
  }
}
```

---

## Step 3: Set Environment Variables

Generate a secure Gateway token and export the API key for your chosen AI provider (swap `ANTHROPIC_API_KEY` for `OPENAI_API_KEY`, `OPENROUTER_API_KEY`, etc.):

```bash
export OPENCLAW_GATEWAY_TOKEN="$(openssl rand -hex 32)"
export ANTHROPIC_API_KEY="your_api_key_here"

# Optional integrations
export DISCORD_BOT_TOKEN="your_discord_bot_token"
export GITHUB_TOKEN="your_github_personal_access_token"
```

---

## Step 4: Run the Container

### Security & Runtime Flags Explained
* **`--cap-drop ALL`**: Strips all Linux kernel capabilities from the container, leaving zero elevated root privileges:

  | Dropped Capability | Prevents |
  |---|---|
  | `CAP_NET_BIND_SERVICE` | Binding to privileged ports (< 1024) |
  | `CAP_NET_RAW` | Raw sockets and packet sniffing |
  | `CAP_SYS_ADMIN` | Mounting filesystems and admin syscalls |
  | `CAP_CHOWN` | Changing file ownership |
  | `CAP_KILL` | Sending signals to arbitrary processes |
* **`-v ~/.openclaw:/home/openclaw/.openclaw`**: Persists your `openclaw.json`, memory, credentials, and custom `workspace/skills`.
* **`-v "$PWD":/work`**: Mounts your current directory into `/work` (quoted to safely handle folder paths with spaces).
* **`--net host`**: Shares host networking so the Gateway UI is accessible on `127.0.0.1:18789` and can reach local services (like Ollama).
* **`-v /var/run/docker.sock:/var/run/docker.sock`**: Allows OpenClaw to manage local Docker containers/sandboxes (remove this line if not needed).

### Start Interactively (For Testing)
```bash
docker run -it --rm \
  --name openclaw \
  -e OPENCLAW_GATEWAY_TOKEN=${OPENCLAW_GATEWAY_TOKEN} \
  -e ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY} \
  -e DISCORD_BOT_TOKEN=${DISCORD_BOT_TOKEN} \
  -e GITHUB_TOKEN=${GITHUB_TOKEN} \
  --cap-drop ALL \
  -v "$PWD":/work \
  -v ~/.openclaw:/home/openclaw/.openclaw \
  -w /work \
  --net host \
  -v /var/run/docker.sock:/var/run/docker.sock \
  aimvector/openclaw
```

### Start in the Background (Production / HomeLab)
Replace `-it --rm` with `-d --restart unless-stopped`:

```bash
docker run -d \
  --name openclaw \
  --restart unless-stopped \
  -e OPENCLAW_GATEWAY_TOKEN=${OPENCLAW_GATEWAY_TOKEN} \
  -e ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY} \
  -e DISCORD_BOT_TOKEN=${DISCORD_BOT_TOKEN} \
  -e GITHUB_TOKEN=${GITHUB_TOKEN} \
  --cap-drop ALL \
  -v "$PWD":/work \
  -v ~/.openclaw:/home/openclaw/.openclaw \
  -w /work \
  --net host \
  -v /var/run/docker.sock:/var/run/docker.sock \
  aimvector/openclaw
```

---

## Step 5: Access the Control UI & Pair Channels

1. Open the Control UI in your browser:
   ```text
   http://127.0.0
   ```
2. Navigate to **Settings** and paste your `OPENCLAW_GATEWAY_TOKEN` to authenticate.
3. *(Optional)* If using Discord or another DM channel, send a message to your bot and approve the pairing code inside the container:
   ```bash
   docker exec -it openclaw openclaw pairing approve discord <PAIRING_CODE>
   ```
****

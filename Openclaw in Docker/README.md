# OpenClaw in Docker (Hardened Setup)

A self-hosted, least-privilege Docker setup for [OpenClaw](https://github.com/openclaw/openclaw) based on Ubuntu. This build packages Node.js 24, the OpenClaw runtime, and the GitHub CLI (`gh`) under a dedicated non-root user (`openclaw`) with dropped Linux capabilities (`--cap-drop ALL`) and persistent local configuration.

---

## Project Structure

```text
.
├── Dockerfile        # Custom Ubuntu + Node.js 24 + OpenClaw + GitHub CLI image
├── entrypoint.sh     # Bootstraps plugins and starts the Gateway on LAN
├── openclaw.json     # Base OpenClaw configuration template
└── README.md         # Setup and deployment guide
```

---

## Step 1: Build the Custom Docker Image

From the project root directory, build the image:

```bash
docker build -t openclaw:local .
```

### What's Inside the Image:
* **Base OS:** `ubuntu:latest`
* **Runtime:** Node.js 24.x (via NodeSource)
* **CLI Tools:** `git`, `curl`, `bash`, `tree`, and GitHub CLI (`gh` v2.96.0)
* **User Security:** Runs as non-root user `openclaw` (UID 1000) and installs OpenClaw with `--no-onboard` so no credentials are baked into image layers.

---

## Step 2: Configure OpenClaw

Create the persistent state directory on your host machine:

```bash
mkdir -p ~/.openclaw
```

Choose one of the following options to set up `~/.openclaw/openclaw.json`:

### Option A: Generate a Fresh Config via Interactive Onboarding (Recommended)
Run a temporary container overriding the entrypoint to `bash`, then use OpenClaw's built-in wizard to select your preferred AI provider (Anthropic, OpenAI, OpenRouter, etc.) and messaging channels:

```bash
docker run -it --rm \
  -v ~/.openclaw:/home/openclaw/.openclaw \
  --entrypoint bash \
  openclaw:local
```

Inside the container shell, run:
```bash
openclaw onboard --classic
exit
```

### Option B: Use the Included `openclaw.json` Template
Copy `openclaw.json` into `~/.openclaw/` and ensure `agents.defaults.model.primary` matches your chosen provider:

```bash
cp openclaw.json ~/.openclaw/
```

---

## Step 3: Set Environment Variables

Generate a secure Gateway token and export the API key for your chosen AI provider (swap `ANTHROPIC_API_KEY` for `OPENAI_API_KEY`, `OPENROUTER_API_KEY`, etc., as needed):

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
* **`--cap-drop ALL`**: Strips all Linux kernel capabilities from the container, leaving zero elevated root privileges.
* **`--net host`**: Shares host networking so the Gateway UI is accessible on `127.0.0.1:18789`.
* **`-v ~/.openclaw:/home/openclaw/.openclaw`**: Persists your `openclaw.json`, memory, credentials, and custom `workspace/skills`.
* **`-v "$PWD":/work`**: Mounts your current directory into `/work` (quoted to safely handle folder paths with spaces).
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
  openclaw:local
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
  openclaw:local
```

---

## Step 5: Access the Control UI

1. Open the Control UI in your browser:
   ```text
   http://127.0.0.1:18789/
   ```
2. Navigate to **Settings** and paste your `OPENCLAW_GATEWAY_TOKEN` to authenticate.

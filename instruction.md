# Tag101 Miner Setup Guide

This guide walks through environment setup, wallet registration, configuration, and running a Tag101 miner on **Bittensor subnet 101 (netuid 101)**.

Tag101 is a decentralized semantic tagging network. Validators send miners X/Twitter posts; miners return tags; validators score responses and set on-chain weights. Miners with consistently high scores receive TAO emission.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Hardware and Network Requirements](#hardware-and-network-requirements)
3. [Create and Register a Wallet](#create-and-register-a-wallet)
4. [Install Tag101](#install-tag101)
5. [Configure the Miner](#configure-the-miner)
6. [Run the Miner](#run-the-miner)
   - [Option A: Docker (Recommended)](#option-a-docker-recommended)
   - [Option B: PM2](#option-b-pm2)
   - [Option C: Direct CLI](#option-c-direct-cli)
7. [Custom Miner Logic](#custom-miner-logic)
8. [Monitor and Operate](#monitor-and-operate)
9. [Troubleshooting](#troubleshooting)
10. [How to Maximize Emission](#how-to-maximize-emission)

---

## Prerequisites

Before you begin, make sure you have:

- **Ubuntu 24.04** (recommended) or another Linux x86_64 host
- **Python 3.12+**
- **Git**
- A **Bittensor wallet** with enough TAO to register on subnet 101
- An **OpenAI API key** (for the default reference miner), or your own custom tagger
- A **publicly reachable IP and open axon port** so validators can query your miner

Optional but recommended for production:

- **Docker** and **Docker Compose** support
- **PM2** (if you prefer running Python directly on the host)

---

## Hardware and Network Requirements

Minimum specs from `min_compute.yml`:

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| CPU | 2 cores @ 2.0 GHz | 4 cores @ 3.0 GHz |
| RAM | 8 GB | 16 GB |
| Storage | 20 GB SSD | 50 GB SSD |
| GPU | Not required | Not required |
| Download bandwidth | 100 Mbps | — |
| Upload bandwidth | 20 Mbps | — |

Your miner axon must be reachable from the internet. Validators query miners over the Bittensor axon endpoint, so configure `--axon.external_ip` and `--axon.port` correctly.

---

## Create and Register a Wallet

### 1. Install Bittensor CLI (if not already installed)

```bash
pip install bittensor
```

### 2. Create a wallet

```bash
btcli wallet new_coldkey --wallet.name <WALLET_NAME>
btcli wallet new_hotkey --wallet.name <WALLET_NAME> --wallet.hotkey <HOTKEY_NAME>
```

Wallet files are stored under `~/.bittensor/wallets/` by default.

### 3. Register on subnet 101

```bash
btcli subnet register \
  --netuid 101 \
  --wallet.name <WALLET_NAME> \
  --wallet.hotkey <HOTKEY_NAME> \
  --subtensor.network <SUBTENSOR_ENDPOINT>
```

Replace `<SUBTENSOR_ENDPOINT>` with your target network, for example:

- `finney` — mainnet
- `test` — testnet

Registration requires TAO. Check registration cost and availability before registering:

```bash
btcli subnet list --subtensor.network finney
```

### 4. Verify registration

```bash
btcli wallet overview \
  --wallet.name <WALLET_NAME> \
  --subtensor.network finney
```

Your hotkey should appear on netuid 101.

---

## Install Tag101

### 1. Clone the repository

```bash
git clone <REPO_URL> tag101
cd tag101
```

### 2. Create a virtual environment

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

### 3. Install the package

```bash
pip install --upgrade pip
pip install -e .
```

This installs Tag101 and all dependencies, including Bittensor, sentence-transformers, and spaCy.

### 4. Verify installation

```bash
tag101-miner --help
```

You should see miner CLI options including `--netuid`, `--wallet.name`, and `--axon.port`.

---

## Configure the Miner

The miner needs four categories of configuration:

1. **Wallet and subnet** — netuid, wallet name, hotkey, subtensor network
2. **Axon networking** — external IP and port
3. **OpenAI credentials** — for the default reference miner
4. **Optional overrides** — custom task module, task server URL

### Environment variables

| Variable | Required | Description |
|----------|----------|-------------|
| `OPENAI_API_KEY` | Yes (default miner) | API key for tag generation |
| `OPENAI_BASE_URL` | No | Defaults to `https://api.openai.com/v1` |
| `OPENAI_MODEL` | No | Defaults to `gpt-4o-mini` |
| `TASK_SERVER_URL` | No | Defaults to `https://crawler.tag101.ai` |
| `TASK_MINER_MODULE` | No | Python module path for a custom solver |
| `MINER_AXON_TO_PUBLIC_METAGRAPH` | No | Set to `true` to skip private axon announcement |

### Example env file values

```bash
# OpenAI (default reference miner)
OPENAI_API_KEY=sk-...
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=gpt-4o-mini

# Axon
AXON_PORT=8091
AXON_EXTERNAL_IP=<YOUR_PUBLIC_IP>

# Wallet paths (Docker/PM2 deploy scripts)
WALLET_HOST_PATH=/home/user/.bittensor/wallets
STATE_HOST_DIR=/home/user/node-state/miner

# Miner CLI args
NODE_ARGS=--netuid 101 --subtensor.network finney --wallet.name <WALLET_NAME> --wallet.hotkey <HOTKEY_NAME> --logging.info
```

### Open firewall port

If you use a cloud VPS, open your axon port in the provider firewall and on the host:

```bash
sudo ufw allow <MINER_AXON_PORT>/tcp
```

---

## Run the Miner

Choose one of the deployment methods below.

---

### Option A: Docker (Recommended)

Docker keeps the runtime consistent and supports built-in auto-update.

#### 1. Install Docker

```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo usermod -aG docker $USER
```

Log out and back in so group membership takes effect.

#### 2. Build the image

```bash
python -m tag101.deploy.docker_node build --image tag101:latest
```

#### 3. Create env file

```bash
cp deploy/miner.docker.example miner.env
```

Edit `miner.env` and set:

- `WALLET_HOST_PATH` — path to your Bittensor wallets on the host
- `STATE_HOST_DIR` — directory for miner state/logs
- `AXON_PORT` — port validators will connect to
- `AXON_EXTERNAL_IP` — your public IP address
- `OPENAI_API_KEY` — your OpenAI key
- `NODE_ARGS` — wallet name, hotkey, network, logging level

Example `NODE_ARGS`:

```bash
NODE_ARGS=--netuid 101 --subtensor.network finney --wallet.name E --wallet.hotkey E_01 --logging.info
```

#### 4. Start the miner

mkdir -p /root/node-state/E_05
sudo ufw allow 8095/tcp

```bash
python -m tag101.deploy.docker_node start \
  --role miner \
  --name E_05 \
  --env-file E_05.env
```

#### 5. Useful Docker commands

```bash
# Check status
python -m tag101.deploy.docker_node status --name sn101-miner
python -m tag101.deploy.docker_node status --name E_03

# View logs
docker logs -f sn101-miner
docker logs -f E_04

# Restart
python -m tag101.deploy.docker_node restart \
  --role miner \
  --name sn101-miner \
  --env-file miner.env

# E_02
python -m tag101.deploy.docker_node restart \
  --role miner \
  --name E_02 \
  --env-file E_02.env

# E_03
python -m tag101.deploy.docker_node restart \
  --role miner \
  --name E_03 \
  --env-file E_03.env

python -m tag101.deploy.docker_node restart \
  --role miner \
  --name E_05 \
  --env-file E_05.env

# Stop
python -m tag101.deploy.docker_node stop --name sn101-miner
python -m tag101.deploy.docker_node stop --name sn101-miner
```

---

### Option B: PM2

PM2 runs the miner as a managed host process with auto-restart.

#### 1. Install PM2

```bash
npm install -g pm2
```

#### 2. Create env file

```bash
cp deploy/miner.pm2.env.example miner.pm2.env
```

Edit `miner.pm2.env`:

- `PYTHON_BIN` — path to venv Python, e.g. `/home/user/tag101/.venv/bin/python`
- `WALLET_HOST_PATH`, `STATE_HOST_DIR`, `AXON_PORT`, `AXON_EXTERNAL_IP`
- `OPENAI_API_KEY`
- `NODE_ARGS`

#### 3. Start the miner

```bash
python -m tag101.deploy.pm2_node start \
  --role miner \
  --name sn101-miner \
  --env-file miner.pm2.env
```

#### 4. Useful PM2 commands

```bash
# Check status
python -m tag101.deploy.pm2_node status --name sn101-miner
python -m tag101.deploy.pm2_node status --name sn101-miner


# View logs
pm2 logs sn101-miner

# Restart
python -m tag101.deploy.pm2_node restart \
  --role miner \
  --name sn101-miner \
  --env-file miner.pm2.env

# Stop
python -m tag101.deploy.pm2_node stop --name sn101-miner
```

---

### Option C: Direct CLI

Run the miner directly in your virtual environment (good for development and testing).

#### 1. Activate the virtual environment

```bash
source .venv/bin/activate
```

#### 2. Set OpenAI credentials

```bash
export OPENAI_API_KEY=sk-...
export OPENAI_BASE_URL=https://api.openai.com/v1
export OPENAI_MODEL=gpt-4o-mini
```

#### 3. Start the miner

```bash
tag101-miner \
  --netuid 101 \
  --subtensor.network finney \
  --wallet.name <WALLET_NAME> \
  --wallet.hotkey <HOTKEY_NAME> \
  --axon.port <MINER_AXON_PORT> \
  --axon.external_ip <YOUR_PUBLIC_IP> \
  --logging.info
```

Or run as a module:

```bash
python -m tag101.miner \
  --netuid 101 \
  --subtensor.network finney \
  --wallet.name <WALLET_NAME> \
  --wallet.hotkey <HOTKEY_NAME> \
  --axon.port <MINER_AXON_PORT> \
  --axon.external_ip <YOUR_PUBLIC_IP> \
  --logging.info
```

---

## Custom Miner Logic

The default miner uses OpenAI to generate tags. For competitive emission, most miners implement their own tagger.

### Expected interface

Your solver receives a post string and returns a list of up to **3 tags**:

```python
def generate_tags(post: str) -> list[str]:
    # Return up to 3 lowercase, relevant, distinct tags
    return ["tag one", "tag two", "tag three"]
```

See the reference implementation in `tasks/sn101_reference/core/miner.py`.

### Override the default solver

**Option 1 — environment variable:**

```bash
export TASK_MINER_MODULE=your_package.your_miner_module
```

**Option 2 — CLI flag:**

```bash
tag101-miner ... --task.miner_module your_package.your_miner_module
```

**Option 3 — in `NODE_ARGS` (Docker/PM2):**

```bash
NODE_ARGS=--netuid 101 ... --task.miner_module your_package.your_miner_module
```

Your module must expose a `handler()` function or be loadable by the task registry. The simplest path is to follow the pattern in `tasks/sn101.py` and register a custom `solve_problem` function.

### Tag quality guidelines

Each tag is scored on:

- **Consensus (60%)** — alignment with other miners' tags
- **Validity (40% × diversity)** — relevance to the post and proper format
- **Diversity** — tags must be distinct from each other

Good tags are:

- Lowercase
- 1–5 words each
- Relevant to the post content
- Semantically distinct from your other tags
- Free of URLs, emoji-only text, and duplicates

---

## Monitor and Operate

### What to look for in logs

Successful startup:

```
miner serving at block <N>
MINER_PRIVATE_AXON_ANNOUNCED netuid=101 block=<N>
```

When a validator queries you:

```
MINER_SOLVED_TASK task=<id> kind=sn101.tags.v1 elapsed=<seconds> answer_keys=['tags']
```

### Keep the miner online

Validators score miners over many tasks using an exponential moving average (EMA). Short downtime hurts your accumulated score. Use Docker or PM2 for automatic restarts.

### Auto-update

Both Docker and PM2 deploy scripts support git-based auto-update monitors. By default, the deploy scripts start an update watcher that pulls new code and restarts the node. Disable with `--no-auto-update` if you manage updates manually.

### Check on-chain incentive

```bash
btcli wallet overview \
  --wallet.name <WALLET_NAME> \
  --subtensor.network finney
```

Look for your hotkey's incentive and emission on netuid 101.

---

## Troubleshooting

### Hotkey not registered

```
Hotkey <key> is not registered on netuid 101.
```

Register your hotkey on subnet 101 (see [Create and Register a Wallet](#create-and-register-a-wallet)).

### Missing OpenAI API key

```
Set OPENAI_API_KEY or replace OPENAI_KEY in core/miner.py.
```

Set `OPENAI_API_KEY` in your environment or implement a custom miner module.

### Validators cannot reach your axon

- Confirm `AXON_EXTERNAL_IP` is your **public** IP, not `127.0.0.1`
- Confirm the axon port is open in your firewall and cloud security group
- Docker uses host networking by default (`DOCKER_NETWORK=host`), so no port mapping is needed

### Private axon announcement failed

```
private miner axon startup announcement failed
```

Check connectivity to the task server (`https://crawler.tag101.ai` by default). If you only want to use the public metagraph axon, set:

```bash
MINER_AXON_TO_PUBLIC_METAGRAPH=true
```

Or pass `--miner.axon_to_public_metagraph`.

### Empty or low scores

- Ensure you return **up to 3 tags** per post
- Tags must be relevant, well-formed, and distinct
- The reference OpenAI miner is a baseline; custom logic is needed to compete

### Python version error

Tag101 requires **Python 3.12+**. Check your version:

```bash
python3 --version
```

---

## How to Maximize Emission

Emission flow:

1. Validators send you X posts from a curated whitelist (initially AI-related accounts).
2. You return up to 3 tags within the **120-second** time limit.
3. Validators score each tag and update a running scoreboard.
4. Validators set on-chain weights from aggregated scores.
5. Bittensor distributes TAO to miners proportional to weights.

Scoring formula per tag:

```
TagScore = 0.6 × Consensus + 0.4 × Validity × Diversity
MinerScore = average of your tag scores
```

To earn emission consistently:

1. **Stay registered and online** with a reachable axon.
2. **Return 3 high-quality tags** for every post.
3. **Match network consensus** — tags aligned with other strong miners score higher.
4. **Stay grounded in the post** — irrelevant tags get zero validity.
5. **Avoid redundant tags** within your own submission.
6. **Improve your tagger** — competitive miners use custom models, not just the default OpenAI prompt.

---

## Quick Reference

```bash
# Install
python3.12 -m venv .venv && source .venv/bin/activate
pip install -e .

# Register on subnet
btcli subnet register --netuid 101 --wallet.name <W> --wallet.hotkey <H> --subtensor.network finney

# Docker run
cp deploy/miner.docker.example miner.env   # edit values
python -m tag101.deploy.docker_node build --image tag101:latest
python -m tag101.deploy.docker_node start --role miner --name sn101-miner --env-file miner.env

# Direct run
export OPENAI_API_KEY=sk-...
tag101-miner --netuid 101 --subtensor.network finney \
  --wallet.name <W> --wallet.hotkey <H> \
  --axon.port 8091 --axon.external_ip <IP> --logging.info
```

For validator setup, see `README.md` and `deploy/validator.docker.example`.

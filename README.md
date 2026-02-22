# 🚀 Ubuntu Setup Guide for Personal AI Employee Hackathon

This guide provides a clean and modern Ubuntu setup for building your Personal AI Employee project (Claude Code + Obsidian + Watchers stack). It is optimized for Ubuntu and WSL users.

---

# 🧰 System Requirements

* Ubuntu 20.04+ or WSL Ubuntu
* 8GB RAM minimum (16GB recommended)
* Stable internet connection

---

# 🐍 1. Python Setup (Latest + Clean)

## Check current version

```bash
python3 --version
```

## Install Python 3.13 (Recommended)

```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt update
sudo apt install python3.13 python3.13-venv python3.13-dev -y
```

## Set Python 3.13 as default

```bash
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.13 1
```

## Install pip and upgrade

```bash
sudo apt install python3-pip -y
python3 -m pip install --upgrade pip
```

## Install UV (Modern Python Manager)

```bash
pip install uv
uv --version
```

---

# 🟢 2. Node.js Setup (Required for MCP Servers)

## Install NVM (Best for Ubuntu)

```bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
```

## Install Node.js 24 LTS

```bash
nvm install 24
nvm use 24
nvm alias default 24
```

## Verify installation

```bash
node -v
npm -v
```

---

# 🤖 3. Install Claude Code CLI

```bash
npm install -g @anthropic-ai/claude-code
claude --version
```

---

# 📦 4. Install Obsidian (Local AI Dashboard)

```bash
wget https://github.com/obsidianmd/obsidian-releases/releases/latest/download/obsidian_amd64.deb
sudo apt install ./obsidian_amd64.deb
```

Create a new vault:

```
AI_Employee_Vault
```

---

# 🔧 5. Install Git

```bash
sudo apt install git -y
git --version
```

---

# ⚙️ 6. Optional but Recommended Tools

## PM2 (Keep Watchers Alive 24/7)

```bash
npm install -g pm2
```

Use PM2 to run watchers:

```bash
pm2 start gmail_watcher.py --interpreter python3
pm2 save
pm2 startup
```

---

# ✅ Final Checklist

Ensure the following are working:

* Python 3.13+ installed and accessible via `python3`
* pip and uv installed
* Node.js 24+ installed
* Claude Code CLI installed and verified
* Obsidian installed and vault created
* Git installed
* (Optional) PM2 installed for process management

---

# 🎯 Recommended Folder Name

```
AI_Employee_Vault
```

---

# 💡 Pro Tips

* Use Ubuntu for best compatibility with AI tools
* Prefer NVM for Node version management
* Keep secrets in `.env` files (never commit to GitHub)
* Use PM2 or systemd for always-on AI agents

---

# 🏁 You're Ready!

Your Ubuntu system is now fully prepared for building a Personal AI Employee with:

* Claude Code (Reasoning Engine)
* Obsidian (Memory + Dashboard)
* Python Watchers (Sensors)
* MCP Servers (Actions)

Happy Building 🚀

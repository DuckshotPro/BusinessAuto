# Installation Guide

## System Requirements

- Python 3.8+
- Node.js 16+
- Git
- 2GB RAM minimum
- 1GB disk space

## Step-by-Step Installation

### 1. Clone Repository
```bash
git clone https://github.com/yourusername/parking-lot-automation.git
cd parking-lot-automation
```

### 2. Run Setup Script
```bash
chmod +x setup_automation.sh
./setup_automation.sh
```

### 3. Configure Environment
```bash
cp .env.example .env
nano .env  # Add your API keys
```

### 4. Start System
```bash
./dashboard_startup.sh start
```

## Troubleshooting

If installation fails:
1. Check Python version: `python3 --version`
2. Check Node version: `node --version`
3. Install missing dependencies: `pip3 install -r requirements.txt`

# 🚗 Parking Lot Automation Dashboard

Unified automation system for parking lot maintenance businesses specializing in striping and sealcoating services targeting apartment complexes.

![Dashboard Preview](https://img.shields.io/badge/Status-Active-green) ![License](https://img.shields.io/badge/License-MIT-blue) ![Python](https://img.shields.io/badge/Python-3.8+-yellow)

## ✨ Features

### 🎯 Marketing Automation
- **Lead Generation**: Automatic prospect identification and scoring
- **Email Sequences**: Multi-step nurture campaigns for apartment complex managers
- **Social Media**: Automated Facebook posting and engagement
- **Quote Generation**: Instant quote generation with configurable pricing

### 📊 Business Intelligence
- **Real-time Dashboard**: Live monitoring of all automation systems
- **Performance Analytics**: Track leads, conversions, and ROI
- **Appointment Management**: Automated scheduling with conflict resolution
- **Client Tracking**: Complete CRM integration with data synchronization

### 🔧 System Management
- **Unified Control**: Start/stop/restart all automations from one interface
- **Health Monitoring**: Auto-restart failed services
- **Log Aggregation**: Centralized logging from all systems
- **GitHub Integration**: Works with existing automation workflows

## 🚀 Quick Start

### Prerequisites
```bash
# Required software
- Python 3.8+
- Node.js 16+
- Git
```

### Installation
```bash
# 1. Clone repository
git clone https://github.com/yourusername/parking-lot-automation.git
cd parking-lot-automation

# 2. Run automated setup
chmod +x setup_automation.sh
./setup_automation.sh

# 3. Configure your settings
cp .env.example .env
# Edit .env with your API keys and business info

# 4. Start all systems
chmod +x dashboard_startup.sh
./dashboard_startup.sh start

# 5. Access dashboard
open http://localhost:5000
```

## 📊 Dashboard Features

### Main Interface
- **System Overview**: Real-time status of all automations
- **Business Metrics**: Daily leads, emails sent, appointments booked
- **Performance Charts**: Weekly trends and analytics
- **Control Panel**: Start/stop individual services

### Automation Systems
- 📧 **Marketing Automation**: Lead generation and email campaigns
- 📅 **Calendar Management**: Appointment scheduling and synchronization
- 📬 **Email Processing**: Intelligent email handling and responses
- 👥 **Client Management**: CRM data synchronization
- 🎯 **Lead Scoring**: AI-powered prospect qualification
- 💰 **Quote Generation**: Automated pricing and proposals

## 🔧 Configuration

### 1. Business Setup
Edit `config/business_context.json`:
```json
{
    "business_name": "Your Company Name",
    "specializations": ["striping", "sealcoating"],
    "target_market": "apartment_complexes",
    "service_area": "Your City, State"
}
```

### 2. API Keys
Add to `.env` file:
```env
GEMINI_API_KEY=your_key_here
MAILCHIMP_API_KEY=your_key_here
APOLLO_API_KEY=your_key_here
ZAPIER_WEBHOOK=your_webhook_here
```

### 3. Integration
The system automatically detects and integrates with:
- `calendar_automation.py`
- `email_backlog.py`
- `client_retrieval.py`
- Other existing automation scripts

## 📱 Usage

### Command Line Interface
```bash
# Start all systems
./dashboard_startup.sh start

# Check status
./dashboard_startup.sh status

# View logs
./dashboard_startup.sh logs marketing

# Restart specific service
./dashboard_startup.sh restart-service calendar

# Monitor (auto-restart failed services)
./dashboard_startup.sh monitor &
```

### Web Dashboard
- **URL**: http://localhost:5000
- **Real-time updates** via WebSocket
- **Mobile responsive** design
- **Dark/light mode** toggle

### API Endpoints
- `GET /api/status` - System status
- `POST /api/automation/{name}/start` - Start service
- `POST /api/automation/{name}/stop` - Stop service
- `GET /api/logs` - Recent logs
- `GET /api/metrics` - Business metrics

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Web Dashboard │◄──►│  Flask Backend  │◄──►│   Automation    │
│     (HTML/JS)   │    │   (Python API)  │    │    Scripts      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   WebSocket     │    │   SQLite DB     │    │   External APIs │
│   (Real-time)   │    │   (Metrics)     │    │ (Gemini, etc.)  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 🔐 Security

- **API Key Encryption**: All keys encrypted with AES-256
- **Environment Isolation**: Sensitive data in `.env` files
- **Process Isolation**: Each automation runs independently
- **Secure Storage**: SQLite database for metrics only
- **No Hardcoded Secrets**: All credentials externally configured

## 📖 Documentation

- [Installation Guide](docs/installation.md)
- [Configuration Reference](docs/configuration.md)
- [API Documentation](docs/api.md)
- [Troubleshooting](docs/troubleshooting.md)

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## 🐛 Troubleshooting

### Common Issues

**Dashboard won't start:**
```bash
# Check if port 5000 is available
lsof -i :5000

# View startup logs
cat logs/dashboard.log
```

**Automation stopped:**
```bash
# Check system status
./dashboard_startup.sh status

# Restart specific service
./dashboard_startup.sh restart-service marketing
```

**API key errors:**
```bash
# Verify .env file exists and has correct keys
cat .env

# Check encryption
python3 -c "from dashboard_backend import AutomationMonitor; m = AutomationMonitor()"
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Issues**: [GitHub Issues](https://github.com/yourusername/parking-lot-automation/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/parking-lot-automation/discussions)
- **Email**: your-email@domain.com

## 🌟 Roadmap

- [ ] Docker containerization
- [ ] Advanced analytics dashboard
- [ ] Mobile app integration
- [ ] Multi-tenant support
- [ ] Advanced AI features
- [ ] Integration marketplace

## 💝 Acknowledgments

- Built with Flask, SocketIO, and modern web technologies
- Designed for parking lot maintenance businesses
- Inspired by the need for unified automation control

---
⭐ **Star this repo** if it helps your business automation!

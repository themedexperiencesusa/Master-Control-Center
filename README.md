# Master Control Center

This is the desktop application that controls the agents and workflows etc.

## 🚀 Quick Start

### Prerequisites

- Node.js 16+ or Python 3.8+ (depending on your implementation)
- Git
- Active accounts on the platforms you want to integrate (VSCode Void, Antigravity IDE, AnythingLLM)

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/themedexperiencesusa/Master-Control-Center.git
   cd Master-Control-Center
   ```

2. **Set up your environment**:
   ```bash
   cp .env.example .env
   ```

3. **Configure your API keys** by editing the `.env` file with your actual keys:
   - VSCode Void API key
   - Antigravity IDE API key
   - AnythingLLM API key

4. **Install dependencies** (adjust based on your tech stack):
   ```bash
   npm install
   # or
   pip install -r requirements.txt
   ```

5. **Run the application**:
   ```bash
   npm start
   # or
   python main.py
   ```

## 🔑 API Integrations

Master Control Center integrates with three powerful development tools:

### 1. VSCode Void
AI-powered code editor with intelligent completion and analysis.

**Get your API key**: [VSCode Void Settings](https://voideditor.com/api-keys)

### 2. Antigravity IDE
Next-generation development environment with real-time collaboration.

**Get your API key**: [Antigravity Developer Portal](https://antigravity.dev/settings/api)

### 3. AnythingLLM
Multi-model LLM platform for document processing and AI chat.

**Get your API key**: Open your AnythingLLM instance → Settings → API Keys

## 📚 Documentation

- **[Complete API Integration Guide](docs/API_INTEGRATION_GUIDE.md)** - Detailed setup instructions for all integrations
- **[Configuration Reference](config/api-integrations.json)** - API endpoints and settings

## 🔒 Security

**Important**: Never commit your `.env` file or share your API keys publicly. The `.gitignore` file is configured to protect your sensitive data.

### Best Practices

- Use separate API keys for development and production
- Rotate keys regularly (every 90 days recommended)
- Only grant necessary permissions to each key
- Monitor API usage for unusual activity
- Store production keys in a secure secrets manager

## 📁 Project Structure

```
Master-Control-Center/
├── config/
│   └── api-integrations.json    # API configuration
├── docs/
│   └── API_INTEGRATION_GUIDE.md # Integration documentation
├── .env.example                  # Environment template
├── .gitignore                    # Protected files
├── LICENSE                       # MIT License
└── README.md                     # This file
```

## 🛠️ Configuration

All API integration settings can be found in [`config/api-integrations.json`](config/api-integrations.json). This includes:

- API endpoints for each service
- Feature capabilities
- Authentication methods
- Timeout and retry settings
- Rate limiting configuration

## 🐛 Troubleshooting

### Common Issues

**API Key Not Working?**
- Verify the key is copied correctly (no extra spaces)
- Check if the key has expired
- Ensure proper permissions are granted
- Try regenerating the key

**Connection Timeout?**
- Check your internet connection
- Verify API URLs in `.env` are correct
- Increase timeout in `config/api-integrations.json`

**Rate Limiting?**
- Review your API plan limits
- Implement request caching
- Consider upgrading your plan

For more detailed troubleshooting, see the [API Integration Guide](docs/API_INTEGRATION_GUIDE.md#troubleshooting).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

If you encounter issues:

1. Check the [API Integration Guide](docs/API_INTEGRATION_GUIDE.md)
2. Review [existing issues](https://github.com/themedexperiencesusa/Master-Control-Center/issues)
3. Open a new issue with detailed information

## 🙏 Acknowledgments

- VSCode Void team for their powerful AI editor
- Antigravity IDE for next-gen development tools
- AnythingLLM for flexible LLM integration

---

**Ready to get started?** Copy [`.env.example`](.env.example) to `.env`, add your API keys, and you're good to go! 🎉

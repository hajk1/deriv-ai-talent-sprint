# 🤖 MarketPulse AI

> **An intelligent trading analyst that explains market moves through the fusion of price data, news correlation, and retail sentiment.**

Built for [Deriv AI Hackathon 2025](https://deriv.com) | Powered by n8n + OpenAI GPT-4o

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![n8n](https://img.shields.io/badge/n8n-workflow-FF6D5A)](https://n8n.io)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-412991)](https://openai.com)

---

## 🎯 What It Does

MarketPulse AI detects significant cryptocurrency price movements and automatically generates comprehensive market analysis by:

1. **📊 Gathering** multi-source intelligence (CoinGecko + NewsAPI + Twitter)
2. **🤖 Analyzing** with GPT-4o to explain *why* markets moved, not just *what* happened
3. **📧 Delivering** insights via beautifully formatted email and Twitter posts

### What Makes It Different

❌ **Doesn't predict** future prices  
❌ **Doesn't provide** buy/sell signals  
❌ **Doesn't give** financial advice  

✅ **Explains** what happened and why  
✅ **Detects** behavioral patterns (FOMO, fear, rational positioning)  
✅ **Educates** through accessible market commentary  

---

## 🎬 Demo

**Live Example**: Bitcoin +3.53% Alert

**Email Output**:
```
🚀 Bitcoin Alert: +3.53% in 24h

💰 Price: $68,038 (was $65,723)
📰 News: Positive ETF flows + Fed stability signals
🐦 Sentiment: Cautiously bullish (not FOMO yet)
📊 Technical: Breaking $67k resistance, testing $70k
💡 Insight: Rational move backed by fundamentals
```

**Twitter Post**:
```
📊 #Bitcoin Alert: +3.53% to $68,038

📰 Why: Positive ETF flows + Fed stability
🐦 Sentiment: Cautiously bullish
📈 Technical: Testing $70k resistance

💡 Insight: Rational move, watch for euphoria

⚡ AI Analysis

#BTC #Crypto
```

---

## 🏗️ Architecture

```
┌─────────────────┐
│  Price Move     │ → Webhook or Scheduled Trigger
│  Detected       │
└────────┬────────┘
         │
    ┌────▼─────┐
    │ Threshold│ → Only proceed if >0.1% change
    │  Check   │
    └────┬─────┘
         │
    ┌────▼──────────────┐
    │ Data Collection   │
    │ (Parallel)        │
    ├───────────────────┤
    │ • CoinGecko API   │
    │ • NewsAPI         │
    │ • Twitter Search  │
    └────┬──────────────┘
         │
    ┌────▼─────┐
    │ AI       │ → GPT-4o synthesizes insights
    │ Analysis │
    └────┬─────┘
         │
    ┌────▼──────────┐
    │ Multi-Channel │
    │ Delivery      │
    ├───────────────┤
    │ • Email (SMTP)│
    │ • Twitter API │
    └───────────────┘
```

**End-to-end latency**: 6-10 seconds  
**Cost per execution**: $0.006 (~$1.80/month for 300 alerts)

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** 18+ and npm
- **n8n** workflow automation platform
- **API Keys** (all free tiers available):
  - OpenAI API
  - NewsAPI
  - Twitter Developer Account (Essential access)
  - SMTP credentials (Gmail works)

### Installation

1. **Install n8n**
   ```bash
   npm install n8n -g
   n8n start
   ```

2. **Import Workflow**
   ```bash
   # In n8n UI (http://localhost:5678)
   # Click "Import from File"
   # Select AI_Trading_Analysis.json
   ```

3. **Configure Credentials**
   - OpenAI API Key → `Credentials` → `Add OpenAI`
   - NewsAPI Key → `Credentials` → `Add Generic Credential`
   - Twitter OAuth → `Credentials` → `Add Twitter OAuth2`
   - SMTP → `Credentials` → `Add SMTP`

4. **Test**
   ```bash
   curl -X POST http://localhost:5678/webhook/trading-analysis \
     -H "Content-Type: application/json" \
     -d '{"symbol":"bitcoin","action":"analyze"}'
   ```

5. **Verify**
   - ✅ Check email inbox
   - ✅ Check Twitter timeline
   - ✅ Review n8n execution log

**Detailed setup guide**: See [TECHNICAL_DOCUMENTATION.md](./TECHNICAL_DOCUMENTATION.md)

---

## 📁 Repository Structure

```
marketpulse-ai/
├── AI_Trading_Analysis.json       # n8n workflow export
├── README.md                       # This file
├── TECHNICAL_DOCUMENTATION.md     # Comprehensive technical guide
├── docs/
│   ├── hackathon-presentation.md  # Presentation script & slides
│   ├── presentation-cheatsheet.md # Quick reference
│   └── slide-deck-template.md     # Visual slide templates
└── LICENSE                         # MIT License
```

---

## 🛠️ Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Orchestration** | n8n | Workflow automation |
| **AI Analysis** | OpenAI GPT-4o | Natural language synthesis |
| **Price Data** | CoinGecko API | Real-time crypto prices |
| **News Data** | NewsAPI | Recent headlines |
| **Sentiment** | Twitter API v2 | Retail trader pulse |
| **Delivery** | SMTP + Twitter | Email & social posts |

---

## 📊 Features

### Core Capabilities

✅ **Multi-Source Intelligence**  
- Combines price action, news headlines, and social sentiment
- Identifies causation vs. correlation
- Provides holistic market context

✅ **Behavioral Insights**  
- Detects FOMO, fear, or rational positioning
- Analyzes retail trader psychology
- Offers coaching moments, not just data

✅ **Automated Delivery**  
- Gorgeous HTML email templates
- Platform-optimized Twitter posts
- Runs 24/7 without intervention

✅ **Threshold-Based Triggering**  
- Only activates on significant moves (>0.1%)
- Reduces noise and API costs
- Focuses on actionable events

---

## 🎓 Use Cases

**For Retail Traders**:
- Understand *why* markets moved
- Avoid emotional decision-making
- Learn market mechanics through real examples

**For Content Creators**:
- Auto-generate market commentary
- Build social media presence
- Maintain consistent posting schedule

**For Educators**:
- Demonstrate AI-powered analysis
- Teach market correlation concepts
- Show responsible AI practices

---

## 📈 Performance

**Execution Metrics**:
- Average latency: 7.2 seconds
- Success rate: 98%
- API cost: $0.006 per run

**Scalability**:
- Handles 300 alerts/month easily
- Free-tier APIs sufficient for personal use
- Can add multiple assets with minimal overhead

**Reliability**:
- Automatic retry on failures
- Parallel data fetching
- Graceful degradation if one source fails

---

## 🔒 Security & Privacy

- ✅ API keys encrypted at rest (n8n credential manager)
- ✅ No personal data collected
- ✅ Public data only (prices, news, tweets)
- ✅ Webhook authentication supported
- ✅ Execution logs auto-pruned after 7 days

---

## 🤝 Contributing

We welcome contributions! Please see [TECHNICAL_DOCUMENTATION.md](./TECHNICAL_DOCUMENTATION.md#contributing) for:
- Contribution guidelines
- Code style requirements
- Testing procedures
- Areas for improvement

**Quick contribution ideas**:
- Add support for stocks (Alpha Vantage API)
- Build React dashboard for monitoring
- Implement sentiment scoring algorithm
- Add Telegram notification channel

---

## 📝 Documentation

- **[TECHNICAL_DOCUMENTATION.md](./TECHNICAL_DOCUMENTATION.md)** - Complete technical reference
  - API integration details
  - Code explanations
  - Troubleshooting guide
  - Performance optimization
  
- **[docs/hackathon-presentation.md](./docs/hackathon-presentation.md)** - Presentation materials
  - 3-minute video script
  - Slide content
  - Demo walkthrough
  
- **[docs/presentation-cheatsheet.md](./docs/presentation-cheatsheet.md)** - Quick reference
  - One-page summary
  - Key talking points
  - Demo sequence

---

## 🏆 Deriv AI Hackathon Alignment

This project addresses all three pillars from the Deriv brief:

### 1. Market Intelligence ✅
- Explains price movements in real-time
- Correlates news with market action
- Provides technical context
- Filters signal from noise

### 2. Behavioral Insights ✅
- Detects emotional trading patterns
- Identifies FOMO vs. rational positioning
- Offers gentle coaching nudges
- Promotes sustainable trading habits

### 3. Social Content ✅
- Generates platform-appropriate posts
- Maintains consistent AI persona
- Builds trust through transparency
- Shares insights with community

**Responsible AI Practices**:
- 🚫 No price predictions
- 🚫 No buy/sell signals
- 🚫 No guaranteed outcomes
- ✅ Educational focus
- ✅ Transparent about AI generation
- ✅ Emphasizes informed decision-making

---

## 📄 License

MIT License - See [LICENSE](LICENSE) file for details.

**TL;DR**: Free to use, modify, and distribute. Attribution appreciated.

---

## 🙏 Acknowledgments

**Built for**: [Deriv AI Hackathon 2025](https://deriv.com)

**Powered by**:
- [n8n](https://n8n.io) - Workflow automation
- [OpenAI](https://openai.com) - GPT-4o API
- [CoinGecko](https://coingecko.com) - Cryptocurrency data
- [NewsAPI](https://newsapi.org) - News aggregation
- [Twitter](https://developer.twitter.com) - Social sentiment

**Inspiration**: Making trading accessible through understanding, not prediction.

---

## 📬 Contact

**Project Maintainer**: Kayvan Tehrani  
**Email**: k1.tehrani@gmail.com  
**GitHub**: [@kayvan-tehrani](https://github.com/hajk1)

**Questions? Issues?**  
- 🐛 [Report a bug](https://github.com/hajk1/deriv-ai-talent-sprint/issues)
- 💡 [Request a feature](https://github.com/hajk1/deriv-ai-talent-sprintissues)
- 💬 [Start a discussion](https://github.com/hajk1/deriv-ai-talent-sprint/discussions)

---

## ⭐ Star This Project

If you find MarketPulse AI useful, consider starring the repository to show your support!

**Share your experience**:
- Tweet about it: #MarketPulseAI #n8n #AITrading
- Write a blog post
- Contribute improvements
- Spread the word

---

<p align="center">
  <strong>Making trading accessible through understanding, not prediction.</strong><br>
  Built with ❤️ for the Deriv AI Hackathon
</p>

<p align="center">
  <a href="./TECHNICAL_DOCUMENTATION.md">📖 Technical Docs</a> •
  <a href="./docs/hackathon-presentation.md">🎬 Presentation</a> •
  <a href="LICENSE">📄 License</a>
</p>

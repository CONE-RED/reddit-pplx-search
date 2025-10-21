# 🎯 AI-Powered Reddit Intelligence Platform

> **Transforming Reddit's collective wisdom into actionable business intelligence**

Built by **[Cone Red](https://conered.com)** | Powered by PRAW + Perplexity AI

---

## 🚀 What This Solution Does

This intelligent research platform combines **real-time Reddit data** with **AI-powered semantic analysis** to deliver insights that matter. Unlike traditional social listening tools, our hybrid architecture ensures you get:

- ✅ **Real Reddit URLs** – actual working links to discussions, not hallucinated content
- ✅ **Semantic Intelligence** – AI-ranked results by relevance, not just popularity
- ✅ **Zero Personal Login** – uses app-level credentials, protecting your privacy
- ✅ **Export-Ready Data** – JSON, CSV, and human-readable reports
- ✅ **Configurable Timeframes** – from 24 hours to months of historical data

### 💼 Perfect For

- **Market Research** – understand customer pain points and desires
- **Competitive Intelligence** – track what people say about your industry
- **Product Development** – discover unmet needs and feature requests
- **Trend Analysis** – identify emerging topics before they go mainstream
- **Customer Support** – find common issues and sentiment patterns

---

## 🏗️ How It Works: The Hybrid Architecture

Our solution uses a three-stage intelligence pipeline that combines the best of both worlds:

```mermaid
graph TB
    Start([User Query]) --> Config[Configure Parameters]
    Config --> |Subreddits, Timeframe| Stage1

    subgraph Stage1[" 🔍 STAGE 1: DATA COLLECTION "]
        direction TB
        PRAW[PRAW API Client] --> Reddit[Reddit API]
        Reddit --> Filter{Date Filter}
        Filter --> |Last N Days| Collect[Collect Posts]
        Collect --> Extract[Extract Metadata]
        Extract --> URLs[Real Reddit URLs]
    end

    Stage1 --> |94 Posts| Stage2

    subgraph Stage2[" 🧠 STAGE 2: AI ANALYSIS "]
        direction TB
        Batch[Batch Top 30 Posts] --> Perplexity[Perplexity Sonar Pro]
        Perplexity --> Relevance[Relevance Scoring<br/>0-100]
        Relevance --> Topics[Topic Extraction<br/>3-5 tags]
        Topics --> Summary[Generate Summaries<br/>One-sentence]
        Summary --> Rank[Rank by Business Value]
    end

    Stage2 --> |Analyzed Results| Stage3

    subgraph Stage3[" 💾 STAGE 3: EXPORT "]
        direction TB
        Sort[Sort by Relevance] --> Export{Export Format}
        Export --> |Structured Data| JSON[reddit_hybrid_results.json]
        Export --> |Spreadsheet| CSV[reddit_hybrid_results.csv]
        Export --> |Human Readable| TXT[reddit_hybrid_summary.txt]
    end

    Stage3 --> Output([out/ Directory])

    style Stage1 fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    style Stage2 fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style Stage3 fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style Start fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style Output fill:#fff3e0,stroke:#e65100,stroke-width:2px
```

### Data Flow Details

**Stage 1: Real-Time Collection**
- Connects to Reddit API using app credentials (no personal login)
- Fetches posts from configured subreddits (default: MachineLearning, AI, LocalLLaMA)
- Filters by date range (configurable: 7 days default)
- Captures full metadata: scores, comments, timestamps, authors
- Provides genuine, working Reddit URLs

**Stage 2: Semantic Intelligence**
- Analyzes content with Perplexity Sonar Pro
- Assigns relevance scores (0-100 scale)
- Extracts key topics and themes (3-5 tags per post)
- Generates concise, one-sentence summaries
- Ranks posts by business value and relevance

**Stage 3: Multi-Format Export**
- JSON for API integration and programmatic access
- CSV for spreadsheet analysis (Excel, Google Sheets)
- TXT for executive summaries and reports

### 🧠 Why This Approach Works

```mermaid
graph TD
    subgraph Problem[" ❌ The Challenge "]
        direction TB
        PSearch[Perplexity Search API] -->|reddit.com filter| Zero[Returns 0 Results]
        Reddit[Reddit Crawler Block] --> Zero
        PSonar[Perplexity Sonar API] -->|Training data only| NoURLs[No Real URLs]
    end

    subgraph Solution[" ✅ Our Hybrid Solution "]
        direction TB
        PRAW[PRAW Direct Access] -->|Real-time| RedditData[Authentic Reddit Data]
        RedditData --> URLs[Working URLs + Metadata]
        URLs --> Perplexity[Perplexity Sonar Pro]
        Perplexity --> Intelligence[Semantic Analysis]
        Intelligence --> Combined[Real URLs + AI Insights]
    end

    Problem -.->|Workaround| Solution

    style Problem fill:#ffebee,stroke:#c62828,stroke-width:2px
    style Solution fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style Combined fill:#fff3e0,stroke:#ef6c00,stroke-width:3px
```

**The Challenge:** Perplexity's Search API returns 0 results for Reddit (Reddit blocks crawlers). Their Sonar API provides synthesized information but not real URLs.

**Our Solution:** We bypass this limitation by:
1. Using PRAW to fetch authentic Reddit data directly
2. Leveraging Perplexity's AI to add semantic intelligence
3. Combining both to deliver real URLs with smart ranking

This hybrid approach gives you the **authenticity of raw Reddit data** with the **intelligence of AI analysis**.

---

## 🔌 Integration as a Microservice

Our solution is designed to seamlessly integrate into your existing infrastructure:

```mermaid
graph LR
    subgraph YourApp[" 🏢 Your Application "]
        direction TB
        UI[Web/Mobile UI] --> API[Your Backend API]
        Dashboard[Analytics Dashboard] --> API
        Alerts[Alert System] --> API
    end

    subgraph Reddit_Intel[" 🎯 Reddit Intelligence Service "]
        direction TB
        Scheduler[Cron/Scheduler] --> Script[reddit_perplexity_hybrid.py]
        API_Endpoint[REST Endpoint] --> Script
        Script --> Config[Configuration]
        Script --> Stage1[Data Collection]
        Stage1 --> Stage2[AI Analysis]
        Stage2 --> Storage[(Storage)]
    end

    subgraph Outputs[" 📦 Data Outputs "]
        direction TB
        Storage --> JSON_API[JSON API Response]
        Storage --> CSV_Export[CSV Export]
        Storage --> Webhook[Webhook Events]
    end

    API -->|HTTP Request| API_Endpoint
    Scheduler -->|Daily/Weekly| Script

    JSON_API -->|Real-time Data| API
    CSV_Export -->|Bulk Analysis| Dashboard
    Webhook -->|New Insights| Alerts

    style YourApp fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Reddit_Intel fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
    style Outputs fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

### Integration Options

#### 1️⃣ **Scheduled Reports** (Easiest)
```bash
# Daily cron job
0 9 * * * cd /path/to/reddit_prplx && python reddit_perplexity_hybrid.py
```
Your app reads from `out/` directory on schedule.

#### 2️⃣ **REST API Wrapper** (Recommended)
```python
# Flask/FastAPI endpoint
@app.post("/api/reddit-research")
async def research(query: ResearchQuery):
    # Run script with custom config
    result = run_reddit_analysis(
        subreddits=query.subreddits,
        days=query.days,
        focus=query.focus
    )
    return JSONResponse(result)
```

#### 3️⃣ **Event-Driven** (Advanced)
```python
# Trigger on specific events
@app.on_event("competitor_mention")
async def analyze_reddit():
    # Run analysis and send webhook
    results = await reddit_intel.analyze()
    await webhook.send(results)
```

#### 4️⃣ **Microservice Container** (Enterprise)
```dockerfile
FROM python:3.11-slim
COPY . /app
RUN pip install -r requirements.txt
CMD ["python", "reddit_perplexity_hybrid.py"]
```
Deploy as Docker container with API wrapper.

### Example API Response

```json
{
  "timestamp": "2025-10-21T14:17:16Z",
  "query": "AI agents in business",
  "total_posts": 94,
  "top_insights": [
    {
      "relevance": 100,
      "url": "https://reddit.com/r/MachineLearning/comments/1o9yuxv/",
      "topic": "Self-improving agents",
      "summary": "Agents that learn from execution feedback..."
    }
  ],
  "topics_trending": ["automation", "multi-agent", "LLM tools"],
  "sentiment_score": 72
}
```

---

## 📊 Technical Specifications

### API Integration

**Reddit API (via PRAW)**
- **Authentication**: App credentials (client_id, client_secret)
- **Rate Limits**: 60 requests/minute (free tier)
- **Data Access**: Public posts only
- **No Personal Login**: Uses app-level OAuth2

**Perplexity Sonar Pro**
- **Model**: sonar-pro (latest)
- **Token Usage**: ~1,000 tokens per analysis batch
- **Capabilities**: Semantic analysis, topic extraction, summarization
- **Response Time**: 2-5 seconds per batch

### Data Structure

Each analyzed post includes:

```json
{
  "id": "abc123",
  "subreddit": "MachineLearning",
  "title": "Discussion topic...",
  "url": "https://www.reddit.com/r/MachineLearning/comments/abc123/",
  "score": 342,
  "upvote_ratio": 0.94,
  "num_comments": 87,
  "created_iso": "2025-10-15T14:30:00Z",
  "author": "username",
  "relevance": 95,
  "topics": ["AI agents", "automation", "business"],
  "summary": "One-sentence AI-generated summary of key points"
}
```

### Configuration Options

| Parameter | Default | Description |
|-----------|---------|-------------|
| `SUBREDDITS` | `["MachineLearning", "ArtificialIntelligence", "LocalLLaMA"]` | Target communities |
| `DAYS_LOOKBACK` | `7` | Historical data range |
| `MAX_POSTS_PER_SUB` | `50` | Posts to fetch per subreddit |

Easily customizable in `reddit_perplexity_hybrid.py` lines 81-83.

---

## 🎯 Real-World Performance

**Sample Query**: *"What are the main problems with AI agents in business?"*

**Results** (from actual run on October 21, 2025):

| Metric | Value |
|--------|-------|
| **Total Posts Analyzed** | 94 |
| **Subreddits Covered** | 2 (MachineLearning, LocalLLaMA) |
| **Time Period** | Last 7 days |
| **Top Relevance Score** | 100/100 |
| **Processing Time** | ~12 seconds |

**Key Insights Discovered:**
1. Desktop automation challenges (relevance: 100)
2. Framework selection confusion (relevance: 100)
3. LLM tool calling accuracy issues (relevance: 90)
4. Self-improvement agent architectures (relevance: 100)

---

## ⚙️ Quick Start Guide

### Prerequisites

- Python 3.8+ installed
- Reddit account (for creating app credentials)
- Perplexity API key

### Step 1: Install Dependencies

```bash
# Create virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install required packages
pip install -r requirements.txt
```

### Step 2: Configure Reddit API

1. Visit [Reddit Apps](https://www.reddit.com/prefs/apps)
2. Click "create another app" or "are you a developer? create an app..."
3. Fill in:
   - **Name**: `Your Research Tool`
   - **Type**: Select **"script"**
   - **Redirect URI**: `http://localhost:8080`
4. Copy your credentials:
   - **CLIENT_ID**: 14-character string under app name
   - **CLIENT_SECRET**: 27-character string (click "show")

### Step 3: Add Credentials to `.env`

```bash
PPLX_API_KEY=pplx-your-api-key-here

REDDIT_CLIENT_ID=your_14_char_id
REDDIT_CLIENT_SECRET=your_27_char_secret
REDDIT_USER_AGENT=YourCompanyName/1.0
```

### Step 4: Run the Tool

```bash
python reddit_perplexity_hybrid.py
```

**That's it!** Results will be saved to the `out/` directory.

---

## 📁 Output Files

### 1. `reddit_hybrid_results.json`
Structured data for API integration and further processing.

### 2. `reddit_hybrid_results.csv`
Spreadsheet-ready format for Excel/Google Sheets analysis.

### 3. `reddit_hybrid_summary.txt`
Human-readable executive summary with top 10 results.

**All files include:**
- Real Reddit URLs
- Relevance scores
- Topic tags
- AI-generated summaries
- Engagement metrics (score, comments)

---

## 🔒 Privacy & Security

### What We Do
- ✅ Use app-level credentials (not personal passwords)
- ✅ Access only public Reddit data
- ✅ Store credentials in `.env` (git-ignored)
- ✅ No data sent to third parties
- ✅ Full transparency in code

### What We Don't Do
- ❌ Store or transmit your Reddit password
- ❌ Access private messages or data
- ❌ Share your API keys
- ❌ Collect analytics on your usage

### Reddit API Credentials Explained

**Important**: Reddit credentials are **app credentials**, not your personal password. Think of it like creating an API key for a service – you're giving the tool permission to read public data, not access to your account.

---

## 🚫 Current Limitations

### Technical Constraints

1. **Subreddit Availability**
   - Some subreddits may be private or restricted
   - Solution returns 404 for inaccessible communities
   - No impact on other subreddits in the list

2. **Rate Limits**
   - Reddit API: 60 requests/minute (free tier)
   - Perplexity: Based on your plan
   - Solution stays well within both limits

3. **Historical Data**
   - Reddit API access to older posts depends on subreddit settings
   - Some communities limit historical access

4. **Analysis Batch Size**
   - Analyzes top 30 posts with Perplexity (configurable)
   - Balances accuracy vs. token cost

### Why Not Pure Perplexity Search API?

**The Reality**: Perplexity's Search API returns 0 results for `search_domain_filter=["reddit.com"]` because Reddit blocks their crawler. Their web interface uses different backend systems not exposed in the public API.

**Our Advantage**: By using PRAW, we bypass this limitation entirely while still leveraging Perplexity's AI capabilities for analysis.

---

## 🎨 Customization Examples

### Research Different Topics

```python
# Edit line 81 in reddit_perplexity_hybrid.py
SUBREDDITS = ["startups", "entrepreneur", "SaaS"]
```

### Adjust Timeframe

```python
# Edit line 82
DAYS_LOOKBACK = 30  # Last month
```

### Fetch More Posts

```python
# Edit line 83
MAX_POSTS_PER_SUB = 100  # More data
```

### Customize AI Analysis

```python
# Edit lines 166-182 for custom analysis prompts
analysis_prompt = """Analyze these posts focusing on:
1. Customer pain points
2. Feature requests
3. Competitor mentions
..."""
```

---

## 💡 Use Cases in Action

### Market Research
**Scenario**: SaaS company wants to understand customer frustrations with existing tools.

**Configuration**:
```python
SUBREDDITS = ["SaaS", "startups", "entrepreneur"]
DAYS_LOOKBACK = 14
```

**Analysis Focus**: Pain points, pricing concerns, feature gaps

---

### Competitive Intelligence
**Scenario**: AI startup tracking competitor sentiment.

**Configuration**:
```python
SUBREDDITS = ["ArtificialIntelligence", "MachineLearning", "OpenAI"]
DAYS_LOOKBACK = 7
```

**Analysis Focus**: Product mentions, user experiences, technical issues

---

### Product Development
**Scenario**: Developer tool company seeking feature ideas.

**Configuration**:
```python
SUBREDDITS = ["programming", "webdev", "devops"]
DAYS_LOOKBACK = 30
```

**Analysis Focus**: Workflow challenges, tool requests, integrations

---

## 🔧 Troubleshooting

### "Reddit credentials not found"
→ Add `REDDIT_CLIENT_ID` and `REDDIT_CLIENT_SECRET` to `.env`

### "invalid_client_id"
→ Verify you copied the 14-character ID (under app name, not the secret)

### "invalid_secret"
→ Click "show" next to secret, copy all 27 characters

### "received 404 HTTP response"
→ Subreddit may be private/banned. Remove from list and retry.

### "No posts found"
→ Increase `DAYS_LOOKBACK` or add more active subreddits

### "Perplexity analysis error"
→ Tool continues working, just skips AI ranking (sorts by score instead)

---

## 📈 Scaling Options

### For Higher Volume

1. **Increase subreddit coverage** – monitor 10-20 communities
2. **Automate with cron** – schedule daily/weekly runs
3. **Database integration** – store historical trends
4. **Dashboard integration** – visualize insights in real-time

### Enterprise Features Available

- Multi-account coordination
- Custom AI analysis models
- Real-time monitoring webhooks
- Advanced sentiment analysis
- Cross-platform integration (Twitter, HN, etc.)

**Contact Cone Red** to discuss enterprise implementations.

---

## 🤝 About Cone Red

**Cone Red** specializes in practical AI implementations that solve real business problems. We don't chase hype – we build tools that work.

### Our Approach

1. **Hybrid Intelligence** – combining multiple AI services for optimal results
2. **Real Data First** – no mocks, no hallucinations, just authentic sources
3. **Privacy-Conscious** – your data stays yours
4. **Transparent Code** – you own and understand the solution

### Why This Matters

Many "AI solutions" are black boxes that promise magic but deliver disappointment. We believe in:

- **Showing our work** – you see exactly how insights are generated
- **Realistic expectations** – we explain limitations upfront
- **Pragmatic engineering** – workarounds when APIs don't deliver
- **Business value** – features that drive decisions, not just demos

---

## 📞 Support & Contact

### Get Help

- **Setup Guide**: See `REDDIT_SETUP_GUIDE.md` for detailed walkthrough
- **Code Issues**: Review the inline comments in `reddit_perplexity_hybrid.py`
- **API Questions**: Check official docs for [PRAW](https://praw.readthedocs.io/) and [Perplexity](https://docs.perplexity.ai/)

### Work With Us

Interested in custom AI implementations for your business?

**Cone Red** can help with:
- Custom research tools
- AI-powered analytics
- Multi-platform monitoring
- Automated reporting
- Integration with your existing systems

**Contact**: [Your contact information here]

---

## 📜 License

This solution is provided as a demonstration of Cone Red's capabilities.

For commercial use or custom implementations, please contact us to discuss licensing.

---

## 🙏 Acknowledgments

Built with:
- [PRAW](https://github.com/praw-dev/praw) – Python Reddit API Wrapper
- [Perplexity AI](https://www.perplexity.ai/) – Advanced language models
- [Python](https://www.python.org/) – The language that ties it all together

---

**Ready to turn Reddit discussions into business intelligence?**

Run the tool and see what insights emerge from the world's largest collection of authentic conversations.

```bash
python reddit_perplexity_hybrid.py
```

---

*Built with precision by Cone Red | October 2025*

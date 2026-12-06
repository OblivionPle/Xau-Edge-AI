
# XAU EDGE AI
### AI-Assisted Gold Market Analysis & Monitoring Platform

XAU EDGE AI is a full-stack market analysis and monitoring platform focused on Gold (XAU/USD). It brings together multi-timeframe market data, deterministic analytical models, automated monitoring, and an interactive dashboard into one unified system.

The project explores the intersection of **software engineering, artificial intelligence, data analysis, automation, and quantitative research**.

---

## Overview

The goal of XAU EDGE AI is to develop a structured analytical platform capable of processing market information, evaluating multiple technical conditions, and presenting the results through an accessible monitoring interface.

Rather than relying on slow external AI calls for every decision, its core analysis engine uses deterministic rules and confluence-based evaluation.

## Key Features

- **Multi-Timeframe Analysis** — Processes market information across M5, M15, H1, and H4 timeframes.
- **Deterministic Analysis Engine** — Evaluates technical conditions using structured rules and confluence scoring.
- **Market Data Integration** — Combines gold price data with additional market context, including the US Dollar Index (DXY).
- **Market Monitoring** — Tracks analytical signals and their lifecycle.
- **Automated Backend Processes** — Uses scheduled processes to update analysis and monitor system events.
- **News Analysis** — Provides English and Bahasa Malaysia summaries of relevant macroeconomic news.
- **News Event Protection** — Includes configurable monitoring around high-impact USD economic events.
- **Interactive Dashboard** — Presents analytical information through a responsive web interface.
- **Notifications** — Supports automated Telegram updates and browser notifications.

## System Architecture

<img width="1850" height="1352" alt="mermaid-diagram (1)" src="https://github.com/user-attachments/assets/0a5830bb-cb3a-48a2-bf7a-fe5076c5660a" />

The platform follows a full-stack architecture consisting of several interconnected components.

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Next.js, React, TypeScript | User interface and dashboard |
| Styling | Tailwind CSS | Responsive interface design |
| Backend | Node.js, TypeScript | API routes and analytical processes |
| Database | Supabase PostgreSQL | Persistent data and signal records |
| Authentication | JWT using jose | Authentication and protected operations |
| Deployment | Vercel | Hosting and scheduled backend execution |
| External Data | Swissquote, Yahoo Finance | Market data integration |
| Notifications | Telegram, Browser APIs | Automated updates and alerts |

## Analytical Engine

XAU EDGE AI uses a deterministic, multi-condition analysis framework.

### Intraday Analysis

The intraday framework evaluates:

- H1 directional bias.
- M15 trend alignment.
- DXY inverse confirmation.
- VWAP and breakout momentum.
- M15 rejection and M5 pullback conditions.
- RSI confirmation.
- ATR-based volatility measurements.

### Swing Analysis

The swing framework evaluates:

- H4 directional structure.
- H1 trend confirmation.
- DXY inverse confirmation.
- Price location relative to the H1 EMA20.
- H1 rejection and structural breakout conditions.
- RSI trend confirmation.

The system also incorporates configurable safeguards, including news-event locks, spread monitoring, cooldown periods, and directional loss locks.

## Signal Lifecycle Management

The backend maintains persistent analytical records and tracks their state over time.

The lifecycle includes states such as:

`ACTIVE → BE → TP1 → TP2 → TP3 → WIN / SL`

These states allow the platform to maintain historical records and evaluate system behaviour.

## Engineering Focus

This project involves several areas of software and systems engineering:

- Full-stack application development.
- REST API design and backend architecture.
- Database modelling and persistent state management.
- Multi-source data integration.
- Deterministic analytical systems.
- Scheduled automation.
- Real-time monitoring and notifications.
- Responsive interface development.
- Testing, debugging, and system evaluation.

## Testing & Evaluation

The platform is being evaluated through a structured research process.

The evaluation focuses on:

- Signal lifecycle consistency.
- Analytical condition validation.
- Historical record accuracy.
- System reliability.
- Performance across different market conditions.
- Behaviour across successive software versions.

Testing results should be interpreted within their sample size, test period, and simulation assumptions. They do not establish future financial performance.

## Project Status

**Status:** Active Development & Research

XAU EDGE AI is an evolving engineering project. Features, analytical components, and system architecture may change as testing and development continue.

## Future Development

Potential areas of further development include:

- Expanded analytical validation.
- Improved historical performance reporting.
- More comprehensive automated testing.
- Enhanced data visualisation.
- Improved system observability.
- Further optimisation of backend processes.

## Author

**OblivionPle**

Student engineer exploring the intersection of:

- Software Engineering
- Artificial Intelligence & Machine Learning
- Data Science
- Quantitative Research

XAU EDGE AI represents an independent engineering project involving system architecture, technical design, implementation, and iterative development, with AI-assisted tools used during parts of the development process.

---

*Built as a student engineering and research project.*

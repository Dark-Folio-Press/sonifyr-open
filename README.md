# Sonifyr - Cosmic Music Curator (Open Source Edition)

An AI-powered web application that generates personalized weekly music playlists based on astrological transits and planetary influences.

## Features

- AI chat interface powered by OpenAI GPT-4o for cosmic music recommendations
- Weekly personalized playlists based on birth chart data
- Spotify integration for track searching and playlist export
- Daily horoscopes and transit analysis
- Birth chart generation and interpretation
- Mood tracking with astrological correlation
- Social sharing and PDF export

## Architecture

```
client/          # React 18 + TypeScript + Vite frontend
  src/
    components/  # UI components (Shadcn/Radix)
    pages/       # Route pages
    hooks/       # Custom React hooks
    lib/         # Utilities and API client
server/          # Node.js + Express backend
  services/      # Core service layer
    astrology.ts # Astrological calculations (mock in open-source)
    openai.ts    # AI chat and content generation
    spotify.ts   # Spotify Web API integration
shared/          # Shared types and schema (Drizzle ORM)
```

## Note on Proprietary Components

The full Sonifyr application includes proprietary components not available in this open-source edition:

- **Astrology Engine**: The deterministic astrology calculation engine (natal charts, accurate moon/rising calculations, Swiss Ephemeris integration) is replaced with a mock provider returning sample data
- **Harmonic Correlation Engine**: The system correlating musical harmonics with astrological aspects is stubbed
- **Planetary Frequency Engine**: The planetary orbital-to-frequency mapping engine is stubbed
- **Identity Binding**: Advanced prompt engineering for natal data injection and identity stability enforcement uses simplified prompts

The open-source version demonstrates the application architecture, UI/UX patterns, Spotify integration, and AI prompt structure.

## Getting Started

### Prerequisites

- Node.js 20+
- PostgreSQL database
- OpenAI API key
- Spotify Developer account (for music features)

### Setup

1. Clone the repository
2. Copy `.env.example` to `.env` and fill in your credentials
3. Install dependencies:
   ```bash
   npm install
   ```
4. Set up the database:
   ```bash
   npm run db:push
   ```
5. Start the development server:
   ```bash
   npm run dev
   ```

The app will be available at `http://localhost:5000`.

## Tech Stack

- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, Shadcn/UI
- **Backend**: Node.js, Express, TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **AI**: OpenAI GPT-4o
- **Music**: Spotify Web API
- **Auth**: Custom email/password + OAuth

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT License - see [LICENSE](LICENSE) for details.

## About

Sonifyr is a Dark Folio Lab experiment. Visit [darkfoliopress.com](https://darkfoliopress.com) for more.

# Thorp GitHub Intelligence

> Explore GitHub profiles, top repositories, and language breakdowns with interactive charts.

Customized and maintained by **scondlythorp** based on [OctoProfile](https://github.com/bchiang7/octoprofile) by Brittany Chiang (ISC License).

## Attribution & Modifications

- **Original project:** [`bchiang7/octoprofile`](https://github.com/bchiang7/octoprofile) (author: Brittany Chiang, ISC License)
- **Customizations in this repository:**
  - Rebranded page title, heading, input prompt, and metadata to **Thorp GitHub Intelligence**.
  - Updated GitHub corner link to point to `scondlythorp/thorp-github-intelligence`.
  - Removed original deployment domain and social handle metadata.

## Tech Stack

- [Next.js](https://nextjs.org/) (v9) & React 16
- [GitHub Polyglot](https://github.com/IonicaBizau/node-gh-polyglot)
- [Chart.js](https://www.chartjs.org/)
- [React Flip Move](https://github.com/joshwcomeau/react-flip-move)
- [Styled Components](https://www.styled-components.com/)

## Local Setup

1. Install dependencies:

   ```bash
   npm install --legacy-peer-deps
   ```

2. Run the development server (on Node.js 17+, webpack 4 requires `--openssl-legacy-provider`):

   ```bash
   NODE_OPTIONS=--openssl-legacy-provider npm run dev
   ```

   On Windows PowerShell:

   ```powershell
   $env:NODE_OPTIONS="--openssl-legacy-provider"; npm run dev
   ```

3. Open `http://localhost:3000` in your browser and enter any public GitHub username.

## Notes

- Uses the public GitHub REST API, which is rate-limited to 60 unauthenticated requests per hour per IP.
- No API keys or `.env` file are required to explore public profiles.

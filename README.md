# sudo-proxy

A lightweight, multi-platform CORS reverse proxy built with TypeScript, Nitro, and H3.

---

## Overview

`sudo-proxy` forwards HTTP requests to a target `destination` URL while handling CORS preflight requests, rewriting headers, and optionally enforcing bot protection via Cloudflare Turnstile and signed JWTs. Powered by [Nitro](https://nitro.unjs.io/), it builds cleanly for serverless, edge, and container environments.

## Features

- **CORS Bypass** — Automatically handles preflight (`OPTIONS`) requests and attaches permissive CORS response headers for browser clients.
- **Header Rewriting & Filtering** — Reads, forwards, and filters protected/blacklisted request and response headers.
- **Optional Turnstile + JWT Protection** — Verifies Cloudflare Turnstile tokens and issues short-lived HS256 JWTs (`X-Token` header) bound to the client IP to prevent abuse.
- **Multi-Platform Deployment** — Pre-configured build targets for Cloudflare Workers, AWS Lambda, Netlify Edge Functions, Node.js, and Docker.

> [!NOTE]
> Cloudflare Turnstile verification is recommended for Cloudflare Workers deployments and requires both `TURNSTILE_SECRET` and `JWT_SECRET` environment variables.

## Tech Stack

- **Language:** TypeScript
- **Runtime / Server Framework:** Nitro (`nitropack`), H3
- **Security / Auth:** `jose` (HS256 JWT), Cloudflare Turnstile
- **Tooling:** pnpm, ESLint, Prettier, Docker

## Setup & Installation

This project uses `pnpm` as its package manager.

```bash
# Clone the repository
git clone https://github.com/TammyIsStuckInMyOven/sudo-proxy.git
cd sudo-proxy

# Install dependencies
pnpm install
```

### Environment Variables (Optional)

To enable Turnstile bot protection, configure the following environment variables:

```env
TURNSTILE_SECRET=your_cloudflare_turnstile_secret
JWT_SECRET=your_random_signing_secret
```

## Usage

### Local Development

```bash
pnpm dev
```

Send a `GET` request to the root endpoint to verify the proxy is running, or pass a `?destination=<encoded-url>` query parameter to proxy a request.

### Production Builds

```bash
# Node.js server
pnpm build:node
pnpm start

# Cloudflare Workers
pnpm build:cloudflare

# AWS Lambda
pnpm build:aws

# Netlify Edge Functions
pnpm build:netlify
```

### Docker

```bash
docker build -t sudo-proxy .
docker run -p 3000:3000 sudo-proxy
```

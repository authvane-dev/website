---
title: "Introducing the Authvane self-hosted beta"
description: "Authvane 0.1.0 is out: a headless, multi-tenant identity and access management server that you run on your own infrastructure."
pubDate: 2026-12-15
---

Authvane 0.1.0 is out. It is the first public release of Authvane, an open-source identity and access management (IAM) server for multi-tenant SaaS products, and it is ready for you to run on your own infrastructure.

## Your screens, not ours

Most identity products ask you to send users to a login page they host and style. Authvane takes the opposite approach: it is headless. It never renders a sign-in page and never keeps a server-side session. Your app builds its own sign-in, sign-up and password screens and talks to a stateless REST API. Even when a user signs in with Google, Authvane completes the flow and hands your UI its own tokens, so your app stays in charge of the experience.

Your backend services then verify the issued JSON Web Tokens (JWTs) offline against each app's public key set, and check permissions rather than roles.

## Built for multi-tenant SaaS

One Authvane server hosts many apps. The model is **Platform → App → Tenant → Users and roles**:

- **App managers** run the platform from the built-in management console: apps, clients, permissions, signing keys and audit events.
- **Tenant managers** look after the users and roles of their own tenant, and only their own.
- **End users** sign in through your app.

Every app has its own issuer and its own RS256 signing key pair, so a token issued for one app is invalid in every other. The tenant is read from the signed token, never from a request header.

## What's in 0.1.0

**Authentication**

- Email and password sign-up with email verification, password reset and invitations
- Multi-factor authentication with authenticator apps and recovery codes, set per app to off, optional or required
- Sign-in with Google or any OpenID Connect provider
- ID tokens, a userinfo endpoint and a discovery document per app for the `openid`, `email` and `profile` scopes
- Cloudflare Turnstile on sign-up, sign-in and password reset

**Authorization**

- Role-based access control with an app-wide permission catalog and tenant-scoped roles
- Permissions declared in your services' code, registered automatically when they start
- Role templates copied into every new tenant
- A [Spring Boot starter](https://github.com/authvane-dev/authvane-connector-spring) that validates tokens and enforces `@AppPermission` on your endpoints, published on Maven Central as `dev.authvane:authvane-connector-spring-boot-starter`

**Security and operations**

- Single-use refresh tokens with reuse detection that revokes the whole session chain
- Argon2id password hashing and AES-256 encryption of signing keys at rest
- Account lockout and per-recipient email throttling
- Audit events for security-relevant actions
- Docker images for `linux/amd64` and `linux/arm64` on GitHub Container Registry
- PostgreSQL as the only dependency, with health checks, Prometheus metrics and structured logs

## Try it

You need Docker with Docker Compose and `openssl`. No build step and no email provider are required:

```bash
git clone https://github.com/authvane-dev/authvane.git
cd authvane/docker
cp .env.prod.example .env.prod
```

Set the required values in `.env.prod`, then start Authvane:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml --env-file .env.prod up -d
```

Open http://localhost, create your app manager account and follow the [quick start](https://docs.authvane.dev/getting-started/quickstart) to create your first app, your first user and your first token. Without an SMTP server, Authvane writes verification and invitation links to the backend log, so you can evaluate it without setting up email.

For a real deployment with TLS, a reverse proxy, SMTP, Turnstile and backups, follow the [self-hosting guide](https://docs.authvane.dev/self-hosting/overview).

## What "beta" means

Authvane is ready to try and to run in your own infrastructure. While it is in `0.x`, the API can still change between minor versions, so read the [release notes](https://github.com/authvane-dev/authvane/releases) before you upgrade.

## Open source

The server and the management console are licensed under AGPL-3.0. The Spring Boot starter is Apache-2.0 and the [examples](https://github.com/authvane-dev/authvane-examples) are MIT, so the code you embed in your own services is not covered by the AGPL.

## Tell us what you think

Bug reports, questions and pull requests are welcome on [GitHub](https://github.com/authvane-dev/authvane). If you find a security issue, please report it privately as described in the [security policy](https://github.com/authvane-dev/authvane/blob/main/SECURITY.md) rather than in a public issue.

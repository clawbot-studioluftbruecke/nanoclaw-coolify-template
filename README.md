# NanoClaw on Coolify (Template)

Deploy NanoClaw on Coolify with sane defaults.

## Recommended Coolify App Settings

- **Source**: Public Git repo
- **Repository**: `https://github.com/qwibitai/nanoclaw`
- **Branch**: `main`
- **Build Pack**: `dockerfile`
- **Base Directory**: `/container`
- **Dockerfile Location**: `/Dockerfile`
- **Exposed Port**: `3000` (required by Coolify routing)

## Domain

- Example: `https://nanoclaw-test.studioluftbruecke.xyz`

> NanoClaw is a daemon-style app. A public domain may return `503` unless you add an HTTP status endpoint/reverse-proxy.

## Environment Variables

Set these first:

```env
NODE_ENV=development
CONTAINER_IMAGE=nanoclaw-agent:latest
CONTAINER_TIMEOUT=1800000
IDLE_TIMEOUT=300000
MAX_CONCURRENT_CONTAINERS=2
ASSISTANT_NAME=Andy
```

Then provide credentials (at least one):

```env
CLAUDE_CODE_OAUTH_TOKEN=
# or
ANTHROPIC_API_KEY=
```

## Notes

- `NODE_ENV=development` is required for this upstream Dockerfile because it compiles TypeScript and needs dev dependencies (`tsc`).
- Persisted state/volumes should be configured before production use.
- If you want a healthy public URL, add a lightweight HTTP endpoint process and route it via Coolify.

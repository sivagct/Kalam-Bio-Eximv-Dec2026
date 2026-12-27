# Kalam Bio Solutions

Website source snapshot. Extract this ZIP and put its contents at the root of a new private GitHub repository. GitHub Desktop can commit the full folder (including hidden files) and publish it privately. Do not replace a production branch without a backup: pushes may trigger automatic deployments.

## Build from the repository root
Use Node.js 24 and pnpm 10.34.7. On Linux/macOS:

```sh
pnpm install --frozen-lockfile
pnpm run build
```

- `artifacts/kalambioexim`: React website and public assets. Build output: `artifacts/kalambioexim/dist/public`. For local preview run `pnpm --filter @workspace/kalambioexim run dev` (port 3000).
- `artifacts/api-server`: Express enquiry API. After building run `PORT=3001 NODE_ENV=production pnpm --filter @workspace/api-server run start`.
- `lib`: shared packages and API types.

## Hosting notes
This is the website and API source, not an automatic deployment. Serve the web output with SPA fallback to index.html and route `/api/*` to the API server, preserving the path, before the fallback. The frontend alone, including GitHub Pages, will not send enquiries. For local testing the same proxy is required. Set PRIVATEEMAIL_PASSWORD only in the backend hosting environment and check that outbound SMTP is supported. Never commit passwords. Verify delivery before changing domains. No live credentials, dependencies, build outputs or Git history are included. Retain image credits and check third-party usage rights before redistribution.

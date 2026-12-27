# Yggdrasil (ygg) — edge release and file distribution

[简体中文 / detailed API examples](README.md) · [API reference](API.md) · [MCP integration](MCP.md)

Cloudflare Workers/Hono + D1 + R2 application update catalog and general file distribution. Manage apps, channels, versions, release notes, update policy, MD5/SHA256 metadata and uploaded files. Supports HTTP Range 206 downloads, multipart uploads, optional token checks, a visual admin console and 12 MCP tools. R2 egress pricing does not eliminate storage, operations or Workers costs; actual limits vary.

## Local quick start

Use Node.js and Wrangler with independent local test storage. Check [wrangler.toml.example](wrangler.toml.example) before providing your own binding IDs. Never replace production IDs for an existing instance.

```bash
npm ci
npm test
npm run build
npm run dev
```

Build output is `dist/worker.js`. Configure a disposable D1 schema from [schema.clean.sql](schema.clean.sql) / [schema.sql](schema.sql) and R2 bucket. Use secrets for random `ADMIN_PASSWORD` and `JWT_SECRET` (do not rely on legacy defaults); optional `APP_NAME`. Keep credentials out of clients and Git.

### Example release

In the test admin console, create `com.example.app`, add channel `default`, upload a file you are authorized to distribute, set integer versionCode 10200 and versionName 1.2.0, then check that its release and hash are correct. Query it with a current code of 10000:

```bash
curl -i 'https://ygg.example.workers.dev/api/v1/app/latest?app_id=com.example.app&version_code=10000&channel=default'
curl -i -H 'Range: bytes=0-1023' 'https://ygg.example.workers.dev/api/v1/app/download?app_id=com.example.app'
```

Expected: JSON data containing `has_update`, `is_force`, version metadata and download URL; byte-range download should return partial content 206. When token checks are enabled, send your own token over HTTPS using `X-Ygg-Token` or Bearer authorization, preferable to query parameters which may appear in logs. Verify published SHA256 and Android package signing, and let the OS handle installation consent. Do not bypass signature checks.

General files: `GET /api/v1/files/check?alias=my-config`, `GET /api/v1/files/:id/check`, `GET /api/v1/files/:id/download`, `GET /f/:alias`. The Chinese README has the full JSON and Kotlin update-check example.

## New deployment

Use your own Cloudflare dashboard to create D1 and R2; initialize only a fresh database with the schema. Create Worker, bind D1 as `DB`, R2 as `BUCKET`, configure protected admin and JWT secrets. Choose either dashboard upload of the built single-file Worker or `npm run deploy` after reviewing bindings and deployment target. Preserve existing database, buckets, releases, token configuration and files during upgrades; back up and test separately.

MCP clients use the documented local STDIO or HTTP mode with explicit authorization. See [MCP.md](MCP.md); do not grant unrestricted upload/release access to unknown agents.

Troubleshoot 401/403 by checking credentials and policy, 404 by app ID/channel/release state, incomplete files by Content-Range, length, checksums and the actual R2 binding. See [API.md](API.md) for exact parameters. No production data or deployment was touched to update documentation. Existing project README declares MIT; check actual distribution rights and upstream dependencies before redistributing.

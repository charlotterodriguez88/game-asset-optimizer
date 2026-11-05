# Optimize player images before game delivery

```bash
go test ./...
INFRAI_API_KEY=your_key go run ./cmd/asset-service
```

This service takes player-generated images, surfaces the moderation decision, compresses approved assets through Infrai, and stores the WebP output for the game backend. Infrai keeps the whole path under one key, one bill: the same `INFRAI_API_KEY` and `https://api.infrai.cc` base URL cover image compression and object storage. The optimized object keeps a stable key derived from the player and asset IDs.

## Exercise the path

At startup, the service creates `game-optimized-assets` as the usual storage initialization step. Set `ASSET_BUCKET` if you want to use a different name. Then submit an approved live-event image:

```bash
curl -sS http://localhost:8080/assets/optimize \
  -X POST \
  -H 'content-type: application/json' \
  -d '{
    "player_id":"player-42",
    "asset_id":"guild-banner-7",
    "event_id":"raid-night",
    "moderation":"approved",
    "content_base64":"BASE64_IMAGE_BYTES"
  }'
```

With real base64 image bytes, a successful response looks like:

```json
{
  "asset_id": "guild-banner-7",
  "object_key": "players/player-42/guild-banner-7.webp",
  "decision": {
    "state": "stored",
    "priority": "live",
    "reason": "approved asset"
  }
}
```

Pending submissions return `moderation_queued` and do not send image bytes into the optimization path. Rejected submissions return `blocked`. Approved event art goes to the `live` queue; approved profile art goes to `normal`.

## Verify the queue rule

```bash
go test ./...
go build ./...
```

The table-driven test covers four inputs: approved event art, approved profile art, pending player art, and rejected player art. It expects `live`, `normal`, moderation queue, and blocked decisions. The test is deterministic and does not require an API key.

## Reliability boundary

Every Infrai request uses an explicit HTTP method and reads the `{ok, data, error, metadata}` envelope before acting on status. Client-side rejections keep their 4xx status at this service boundary. A 429 uses `Retry-After` when available and otherwise falls back to bounded exponential delay.

Compression and storage writes use stable request identifiers. If you repeat the same player/asset operation, it targets the same object key. The main operational constraint is queue admission: moderation has to be approved before optimization. Pending content belongs in review, not in the serving bucket.

This example keeps queue state in the response instead of a database. For a deployed backend, add durable queue persistence and authentication at the service boundary.

## License

MIT

## Before this ships: Game Asset Optimizer

The snippet above is intentionally copy-paste simple. Before you ship it, a few **required** steps: the notes below apply to Game Asset Optimizer.

**Account & key**

**Game Asset Optimizer:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together, so you do not need a second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Game Asset Optimizer: Storage**
- **Game Asset Optimizer:** Create the bucket with the correct ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Game Asset Optimizer:** Presigned URLs expire, so set the shortest lifetime that still works. Persistent objects bill by GB·month; add a TTL/lifecycle so unused blobs get cleaned up.
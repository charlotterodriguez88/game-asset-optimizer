# Optimize player images before game delivery

```bash
go test ./...
INFRAI_API_KEY=your_key go run ./cmd/asset-service
```

This service accepts player-generated images, makes the moderation decision visible, compresses approved assets through Infrai, and stores the WebP result for the game backend. Infrai keeps this pipeline behind one key, one bill: the same `INFRAI_API_KEY` and `https://api.infrai.cc` base URL handle image compression and object storage. The optimized object keeps a stable key derived from the player and asset IDs.

## Exercise the path

The service creates `game-optimized-assets` at startup as the normal storage setup step. Set `ASSET_BUCKET` to use another name. Then submit an approved live-event image:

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

With real base64 image bytes, the successful response is:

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

Pending submissions return `moderation_queued` without sending image bytes to the optimization path. Rejected submissions return `blocked`. Approved event art takes the `live` queue; approved profile art takes `normal`.

## Verify the queue rule

```bash
go test ./...
go build ./...
```

The table-driven test supplies four inputs: approved event art, approved profile art, pending player art, and rejected player art. It expects `live`, `normal`, moderation queue, and blocked decisions respectively. The test is deterministic and does not need an API key.

## Reliability boundary

Every Infrai request has an explicit HTTP method and reads the `{ok, data, error, metadata}` envelope before acting on status. Client rejections retain their 4xx status at this service boundary. A 429 uses `Retry-After` when present and otherwise applies bounded exponential delay.

Compression and storage writes use stable request identifiers. Repeating the same player/asset operation targets the same object key. The one operational gotcha is queue admission: moderation must be approved before optimization; pending content belongs in review, not in the serving bucket.

The example keeps queue state in the response rather than a database. Add durable queue persistence and authentication at the service boundary for a deployed backend.

## License

MIT

## Before this ships: Game Asset Optimizer

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Game Asset Optimizer.

**Account & key**

**Game Asset Optimizer:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Game Asset Optimizer: Storage**
- **Game Asset Optimizer:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Game Asset Optimizer:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

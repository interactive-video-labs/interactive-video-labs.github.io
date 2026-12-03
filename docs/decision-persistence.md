# Decision storage and playback progress

The core SDK uses a `DecisionAdapter` to record and retrieve responses to
interactions. Select an adapter based on where the experience runs and how
long decisions need to remain available.

| Adapter | Storage | Typical use |
| --- | --- | --- |
| `InMemoryDecisionAdapter` | In memory for the current page session | Demos or temporary decisions. |
| `LocalStorageDecisionAdapter` | Browser local storage | Remembering choices on the same browser and site origin. |
| `RemoteApiDecisionAdapter` | A JSON API you operate | Server-side storage shared across sessions or devices. |

Pass the chosen adapter to the player configuration. The
[quick start](quick-start.html) shows a local-storage example.

## Remote API behavior

The core README documents default decision endpoints as
`GET|POST|DELETE /sessions/{sessionId}/decisions` and playback progress
endpoints as `GET|PUT /sessions/{sessionId}/progress`, relative to the configured
`baseUrl`. Endpoint paths can be customized. See the
[core SDK README](https://github.com/interactive-video-labs/interactive-video-core#readme)
for request and response shapes and the `RemoteApiDecisionAdapter` options.

The adapter exposes methods for reading and saving progress; it does not
automatically seek the player or periodically save progress. The host
application decides when to restore a position and when to persist it.
Configure error handling for rejected requests rather than treating a failed
sync as a successful save.

## Privacy and reliability

- Choose where learner decisions are stored deliberately and explain that
  behavior to users.
- Do not put secrets or sensitive learner information in browser local storage.
- For remote storage, authenticate requests using your application's
  established credential flow; do not hard-code credentials in public
  client-side code.
- Decide what should happen when offline or when a request fails. Do not assume
  an in-memory adapter provides durable storage.
- Provide a way to clear stored decisions when the product's data policy
  requires it.

Continue to [events and analytics](events-and-analytics.html) or return to the
[documentation home](index.html).

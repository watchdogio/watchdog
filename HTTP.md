# Implement a Watchdog tracking client

Use this checklist with the [native collection guide](https://watchdog.io/docs/native-apps) and [first-party server contract](https://watchdog.io/docs/first-party). Any language with an HTTPS client and JSON encoder can send events.

## Device to first-party server

Use a fixed HTTPS endpoint such as `https://example.org/insights`. Send UTF-8 JSON using POST and `Content-Type: text/plain;charset=UTF-8`. Configure a short timeout and disable redirects and automatic retries. Never include a proxy key, reporting token, bucket key or persistent user identifier in a device build.

```json
{
  "site": "wd_YOUR_SITE_ID",
  "events": [
    {"name": "pageview", "path": "/catalog"},
    {"name": "SortChanged", "path": "/catalog", "props": {"sort": "price"}}
  ]
}
```

| Input | Validation |
| --- | --- |
| Batch | 1–10 events from a single visitor and site, up to 32,768 UTF-8 bytes after encoding. Events share collector receipt time. |
| Name | Nonblank string, at most 80 UTF-8 bytes, no control characters. Reserve `pageview` for visible page or screen changes. |
| Path | Starts with `/`, at most 1,024 UTF-8 bytes. Use a stable route template. Omit queries, fragments and account identifiers. |
| Props | Optional object, at most 2,048 bytes of serialized JSON. Use low-cardinality values. Raw properties are archived. |

Respect consent before collecting. Use an app user agent without device identifiers. Do not invent an Origin or set `first_party` on a native request. The browser tracker manages its own timing and attribution fields.

## First-party server to Watchdog

Use the [Node.js reference route](https://github.com/watchdogio/watchdog-proxy) or implement the contract with your server's HTTP client.

1. Limit request size while reading. Validate the configured site and batch envelope. Rate-limit and apply any app access controls.
2. Forward the original body to `https://t.watchdog.io/v1/events`. Construct fresh headers with the content type, original User-Agent and actual Origin if present. Set `Watchdog-Client-IP` from your verified visitor address and `Watchdog-Proxy-Key` from server configuration. Drop client-supplied forwarding credentials and cookies. Preserve browser timing fields and the tracker signal.
3. Set a five-second upstream timeout. Refuse redirects. Return the collector status with an empty body and `Cache-Control: no-store`. Map network errors to 502 and timeouts to 504. Do not retry.
4. For browser installs also serve GET on the same route. Fetch `https://t.watchdog.io/w.js`, verify the JavaScript content type, and serve the unchanged script with a five-minute public cache lifetime.

## Browser session recording

The [Next.js](https://github.com/watchdogio/watchdog-nextjs) and [Axum](https://github.com/watchdogio/watchdog-axum) integrations follow the site's recording settings by default. A first-party proxy should preserve these two signals.

- On a browser request, `Watchdog-Recording-Detection: off` or a top-level `recording_disabled: true` in the JSON batch disables detection for that request. Send the canonical opt-out header to the collector. The body flag also works with beacons, which cannot set custom headers.
- On an HTTP 202 response, forward `Watchdog-Recording: check` only if the collector returned that exact value and detection was not disabled. Discard other upstream headers. The browser checks recording permission before capture. Ordinary analytics still works when recording is off.

## Test without production data

Mock the transport and inspect a serialized synthetic event. Test byte limits with multibyte text, malformed JSON, an incorrect site, an empty batch, eleven events, spoofed headers and a missing proxy key. Check that a redirect cannot move credentials to another host.

| Response | Client behavior |
| --- | --- |
| 202 | Mark accepted. |
| 204 | Mark discarded and stop. |
| 400, 413 | Fix payload validation. |
| 403, 404 | Check route, key, site and origin policy. |
| 5xx, timeout or lost connection | Treat delivery as uncertain. Replays can count twice. |

On an authorized staging site, verify a single action in **Real-time → Events**. Check **Views** separately for pageviews. A native-only installation can show events verified without the browser first-party signal.

# Watchdog

[Watchdog](https://watchdog.io) is analytics for websites and apps. Track pageviews, screen views and custom actions, watch activity in real time, and keep historical data in your own private S3-compatible bucket. The archive uses Parquet for event rows and JSON for summaries. You can build a local report directly from those files.

[Start tracking](https://watchdog.io/docs) · [Open the demo](https://app.watchdog.io/demo/all) · [Choose a client](#tracking-clients) · [Build a local viewer](https://github.com/watchdogio/watchdog-bucket-spec)

## Choose your integration

| Goal | Start here |
| --- | --- |
| Track a website automatically | [Browser tracker](https://watchdog.io/docs/tracker) for pageviews, SPA navigation and visible time |
| Use Next.js App Router | [Next.js component and route](https://github.com/watchdogio/watchdog-nextjs) · [npm](https://www.npmjs.com/package/@watchdogio/nextjs) |
| Serve the tracker with Rust and Axum | [Axum integration](https://github.com/watchdogio/watchdog-axum) · [crates.io](https://crates.io/crates/watchdogio-axum) |
| Reduce third-party blocking on a Cloudflare site | [Cloudflare Worker + Wrangler](https://github.com/watchdogio/watchdog-cloudflare-worker) serves the script and collects events at `/insights` on your domain |
| Run the first-party proxy on your own server | [Node.js route](https://github.com/watchdogio/watchdog-proxy) with offline tests |
| Track app screens and actions | [Tracking clients](#tracking-clients) for 20 languages and platforms |
| Add a new language | [HTTP contract and verification checklist](HTTP.md) |
| Analyze your files offline | [Bucket format and local viewer](https://github.com/watchdogio/watchdog-bucket-spec) for daily totals and page rankings |
| Query reports or connect an agent | [Reporting API](https://watchdog.io/docs/api), [CLI](https://watchdog.io/docs/cli) and [MCP](https://watchdog.io/docs/mcp) |

## First pageview

1. [Connect a private bucket](https://watchdog.io/docs/bucket) and register your website. Each website has a public site ID.
2. For a direct website installation, load the following script once after consent. Replace the placeholder with your public ID.
3. Visit a test page and check **Real-time → Views**. Once the tracker has loaded, count a completed action with `window.watchdog.track("Signup", { plan: "starter" })`. Look for the action in **Events**.

```html
<script defer src="https://t.watchdog.io/w.js" data-site="wd_YOUR_SITE_ID"></script>
```

For a first-party installation, use the [Cloudflare Worker or Node.js proxy embed](https://watchdog.io/docs/first-party) in place of the direct script. Automatic and manual pageviews on the same route can double-count a visit's views.

## Tracking clients

Each repository includes source, a usage example and offline tests. These clients send individual events to your own HTTPS route. Set up the [first-party server route](https://watchdog.io/docs/first-party) first. Store the proxy key only on the server. Client applications need the endpoint and public site ID.

| Client | Uses | Target |
| --- | --- | --- |
| [iOS · Swift](https://github.com/watchdogio/watchdog-ios) | Swift Package Manager, async/await | iOS 15+, macOS 12+ |
| [Android · Kotlin](https://github.com/watchdogio/watchdog-android) | OkHttp, org.json | Android or JVM |
| [JavaScript](https://github.com/watchdogio/watchdog-javascript) | ES module, fetch | Browser or Node.js 22.18+ |
| [TypeScript](https://github.com/watchdogio/watchdog-typescript) | Typed fetch client | Browser or Node.js 22.18+ |
| [Dart · Flutter](https://github.com/watchdogio/watchdog-dart) | dart:io | Dart 3+, mobile and desktop |
| [C](https://github.com/watchdogio/watchdog-c) | libcurl, json-c | C11 |
| [C++](https://github.com/watchdogio/watchdog-cpp) | libcurl, Boost.JSON | C++17 |
| [C#](https://github.com/watchdogio/watchdog-csharp) | HttpClient, System.Text.Json | .NET 8+ |
| [Elixir](https://github.com/watchdogio/watchdog-elixir) | :httpc, :json | Elixir 1.18+, OTP 27+ |
| [Go](https://github.com/watchdogio/watchdog-go) | net/http | Go 1.22+ |
| [Java](https://github.com/watchdogio/watchdog-java) | HttpClient, org.json | Java 17+ |
| [Lua](https://github.com/watchdogio/watchdog-lua) | Lua-cURL, lua-cjson | Lua 5.4 |
| [Perl](https://github.com/watchdogio/watchdog-perl) | HTTP::Tiny, JSON::PP | Perl 5 with TLS modules |
| [PHP](https://github.com/watchdogio/watchdog-php) | cURL | PHP 8.1+ |
| [Python](https://github.com/watchdogio/watchdog-python) | http.client | Python 3.9+ |
| [R](https://github.com/watchdogio/watchdog-r) | curl, jsonlite | R 4.1+ |
| [Ruby](https://github.com/watchdogio/watchdog-ruby) | Net::HTTP | Ruby 3.1+ |
| [Rust](https://github.com/watchdogio/watchdog-rust) | reqwest, serde_json | Cargo, Rust 2021 edition |
| [Scala](https://github.com/watchdogio/watchdog-scala) | HttpClient, org.json | Scala 2.13.16+, JDK 17+ |
| [Shell](https://github.com/watchdogio/watchdog-shell) | curl, jq | POSIX sh |

The [native app guide](https://watchdog.io/docs/native-apps) covers screen naming, origin settings and verification. Screen views use `pageview`. A custom action can start a visit but does not extend the five-minute online window. Only HTTP 202 confirms acceptance. HTTP 204 means the event was discarded.

## Understand the numbers

Visitors are estimated per site and UTC day. Network or user agent changes can split a visitor, and similar clients can merge. Visits expire after 30 minutes of inactivity. Archived reports may lag the live view until the next batch is sealed. Use one cumulative snapshot per day for historical totals.

Keep credentials, signed links, personal information and raw analytics out of examples, issues and pull requests. For a reproducible report, use synthetic events, the relevant client version, expected behavior and status code.

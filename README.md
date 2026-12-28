<p align="center">
  <img src="assets/icon/covert_logo_1024.png" alt="Covert" width="160" />
</p>

# Covert

Covert is an HTTP debugger, HTTPS interception proxy and API client from [Undercover IT Firm](https://undercoveritfirm.com). Capture requests, check why a response went wrong, or send your own requests to test an API. Use capture only for traffic you’re authorized to inspect.

[![Download latest release](https://img.shields.io/badge/Download-Latest%20release-00897B?style=for-the-badge)](https://github.com/savaskarofficial/covert/releases/latest)
[![Download Android APK](https://img.shields.io/badge/Download-Android%20APK-00897B?style=for-the-badge)](https://github.com/savaskarofficial/covert/releases/latest/download/Covert-android-universal.apk)

Covert runs on Android, Linux and Windows. Release notes list the available downloads, system requirements and installation steps.

## Traffic capture and inspection

Open a session to see its request, response headers and body, connection details and timing. Browse by host or use filters and advanced search to find a request. You can bookmark, comment on or highlight sessions, replay requests, save them to a collection or compare them. Export sessions as HAR, raw HTTP, cURL or code snippets.

Covert can inspect HTTP/1.1 and HTTP/2 and translate between them. On Android, capture runs through a local VPN. You choose which apps to capture, and DNS queries that go through the VPN resolver can appear in Traffic. On desktop, capture runs through the proxy. Traffic includes a WebSocket frame viewer, and the API client has its own WebSocket client.

For HTTPS inspection, the client needs to trust the Covert CA. Apps with certificate pinning may reject it. Pass-through connections and HTTP/3 traffic stay encrypted. For streaming responses, Covert records the full byte count and keeps up to 2 MiB of the body as a preview. An exported preview contains only the bytes Covert kept.

For supported ciphers, you can preview encrypted bodies with compatible `X-Sec-Key` metadata or a key you provide. Covert checks the key, IV, authentication tag and AAD. The preview works from a copy of the captured bytes and headers.

## API client and collections

Create requests in tabs and set their methods, parameters, headers, cookies, authentication and connection options. Send JSON, XML, forms, URL-encoded data, binary files or GraphQL. The response view shows the body, cookies, timing and raw messages, and displays Server-Sent Events as they arrive.

Authentication options include Basic, Bearer, API keys, Digest, NTLM, OAuth and AWS request signing. Use environment or collection variables to switch servers and credentials in saved requests. You can also set proxies, redirects and timeouts. On Android, the API client can use HTTP/3 through Cronet where available. Other transports can fall back to HTTP/2 or HTTP/1.1.

Save requests in nested folders. Covert imports Postman, Insomnia, Hoppscotch, OpenAPI/Swagger, HAR, raw HTTP and native Covert collections. You can export collections, generate request code, convert snippets between supported libraries and export collection test runners for CI/CD.

## Scripts and request chains

Run JavaScript before a request, after a response or on its own. Scripts can read and change request or response data, check results and set environment variables. The visual script editor lets you put together conditions, loops, assertions and data transformations. QuickJS runs scripts with time and memory limits and without browser or Node.js host APIs.

Request Chain runs saved or captured requests in order. Pass response fields, headers, cookies or environment variables to later steps. A chain can include delays, assertions, scripts before or after each step and a stop-on-error setting. Save it to run again.

## GraphQL, gRPC and load testing

Send GraphQL queries and mutations with variables and custom headers. Browse a schema through introspection and use request history to reopen earlier requests.

Load `.proto` files to work with gRPC method and message schemas. Covert can encode and decode protobuf, list services through reflection and send request metadata. Native HTTP/2 handles unary and server-streaming calls, plus queued client and bidirectional messages. gRPC-Web handles unary calls and buffers finite server streams.

Load Tester can run by request count, duration or target rate. Set concurrency and choose a warm-up, ramp-up, spike or step-up pattern. Add response and error assertions, save a profile or export a JSON report to compare throughput, latency and failures. The rate you reach depends on the device, network and server.

## Rules and API comparison

Rules match fields in requests and responses. Combine conditions and set priorities to control when they apply. A rule can rewrite URLs, headers or bodies, block or suspend requests, mirror traffic, serve responses from a file or URL, override DNS destinations, simulate latency or limited bandwidth, set breakpoints or highlight sessions.

API Diff compares URLs, authentication, headers, bodies and connection options across captured traffic, the API client and saved collections. It can compare responses when the selected source has a response snapshot.

## Covert Server

Create a mock API with routes, response bodies, headers, status codes, CORS settings and delays. CRUD routes use editable data and support filtering, sorting and pagination. Mock authentication, WebSocket routes, Server-Sent Events and simulated faults let you test what a client does in each case.

Projects save routes, data, sessions and uploaded files between restarts. Check incoming requests in the server log. Supported routes and export modes can be exported as a Node.js/Express project. Mock authentication belongs in test setups. Review the exported configuration before deploying it.

## Toolbox and certificate tools

The Toolbox has Base64 and URL codecs, hashes, JSON and XML formatting, HEX and image viewers, text comparison, regular expressions, timestamps, random data, QR codes and color conversion. JWT tools can inspect or edit claims and generate, sign or verify tokens with supported algorithms. Smart Auth Inspector identifies common token and authentication formats.

Certificate tools can generate or export the Covert CA, show certificate details and explain how each platform handles trust.

## Collaboration, saved work and settings

Pair devices on your local network with a QR code or with a session key and certificate fingerprint. Paired devices share live traffic over a pinned WSS connection. The optional report server offers a token-protected HTTP viewer for use on a trusted network.

History, favorites and saved projects carry work between sessions. Local backup and restore cover supported app data. With an eligible plan, Cloud Sync can share supported collections, environments, rules, scripts, chains, mock projects, favorites and settings between devices. Keep a local backup if you need to retain a complete copy of your traffic.

In Settings, you can choose the proxy port and upstream proxy, set capture to start automatically or change HTTP/2 interception, Turbo mode and cache-related response headers. You can also set per-app filters, host access rules, capture limits and history retention. Settings include appearance, supported app locks, shortcuts and debug logs. Use account controls to manage sign-in, device sessions and plan access. Some settings and features depend on your platform or plan.

## Get started

1. Install the package for your platform. On Android, open the APK and allow installation from your browser or file manager if prompted. On Linux, make the AppImage executable or install the Debian package through your package manager.
2. Start capture in Traffic. On Android, use VPN mode. For manual proxy capture, point your client to the proxy address and port Covert shows.
3. For HTTPS inspection, generate the Covert CA in Certificates and follow the trust instructions for the client you’re testing.
4. Open the test app or website, then return to Traffic to see its requests and responses.

Reconnect the client after changing interception or Turbo settings so the new settings apply to the connection. Open Documentation in Covert for examples, detailed controls and platform notes.

## Report a problem

Open a [GitHub issue](https://github.com/savaskarofficial/covert/issues) with your Covert version, operating system, steps to reproduce the issue and any error message. For a connection issue, say whether you used VPN capture or a manual proxy and whether HTTP/2 interception was enabled.

Before sharing a HAR file in a public issue, remove cookies, authorization headers and any other private request data.

## License and contact

Covert is proprietary software. See [LICENSE](LICENSE) for its terms. This repository contains release downloads and product information.

- Website [undercoveritfirm.com](https://undercoveritfirm.com)
- Support [support@undercoveritfirm.com](mailto:support@undercoveritfirm.com)
- Telegram [Undercover IT Firm](https://t.me/undercoveritfirm)
- Developer [Sharodshahi Al-Amin](https://t.me/savaskarofficial)

Copyright (c) 2024-2026 Undercover IT Firm. All rights reserved.

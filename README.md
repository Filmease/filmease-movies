# FilmEase for Grok

Find a movie or TV show you can stream tonight, using your country, streaming services, and taste. Save them to your watchlist, rate them, write private reviews, and keep a watch history.

Published by Filmease LLC. Works with Grok Bot, Grok Build, and Cursor. Requires a FilmEase account, which you can create while connecting.

## Connect

1. Add FilmEase from the marketplace.
2. Choose **Authorize** or **Authenticate** when asked.
3. Sign in to FilmEase and approve access.

No API key is needed. Before the marketplace listing is available, Grok Bot users can open **Connect apps → Add a custom connector**, choose **Remote HTTPS**, and enter:

```text
https://mcp.filmease.net/mcp
```

## Try it

- "Find five uplifting movies under two hours that I can stream tonight."
- "Recommend a funny TV show with short episodes, like Frasier."
- "Is Perfect Days streaming on my services?"
- "Show my FilmEase watchlist."
- "Add After Yang to my watchlist."
- "Import my Letterboxd ratings." (attach or paste the list)
- "I watched Arrival last night and would give it a 9."

## What is included

- One skill, `filmease`, that explains when to use each FilmEase tool.
- One remote MCP server over Streamable HTTP. Results are text and links, shown in the app's own format.

The package has no scripts, hooks, or local programs.

## Network, credentials, and data

- The plugin connects to `mcp.filmease.net`. Sign-in and consent happen on `filmease.net`.
- Sign-in uses OAuth 2.1 with PKCE. Access tokens last 45 minutes and are refreshed. The plugin stores no credentials.
- FilmEase receives the tool inputs needed for a request, not your full conversation by default. With your approval it can read or change your ratings, reviews, watchlist, watch history, taste, country, and streaming services.
- The FilmEase service records connection and tool activity, such as tool name, timing, errors, and request summaries, to run and improve the service.
- Reviews are private unless you ask to publish one.

[Privacy](https://www.filmease.net/privacy) · [Terms](https://www.filmease.net/terms) · [Support](https://www.filmease.net/support) · info@filmease.net

## Troubleshooting

- **Needs auth or Disconnected:** open the app under Connect apps and authenticate again.
- **Wrong streaming result:** send the title, country, and service to info@filmease.net.

## License

Proprietary. See [LICENSE](LICENSE). Use of the hosted service is governed by the FilmEase terms.

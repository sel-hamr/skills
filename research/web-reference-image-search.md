# Web reference-image search for a Visual Direction moodboard

Ticket: [sel-hamr/skills#4](https://github.com/sel-hamr/skills/issues/4), part of the wayfinder map [#1 Visual direction skill](https://github.com/sel-hamr/skills/issues/1).
Sources fetched on 2026-12-15 (session clock). Where a live page was behind a bot wall, the note says which archived copy was read instead.

## Answer

An agent can attach real reference images to a **Visual Direction**. It needs one of the dedicated image APIs, though, because the generic harness web search mostly returns pages, not images. Ranked for a moodboard:

1. **Unsplash and Pexels** are the best default. Both are free with an API key, return a full image record (page URL, several image sizes including a thumbnail, photographer name and profile URL, alt text, average colour), and the photo licences allow free use without attribution. The API terms add obligations, though. Unsplash *requires* hotlinking its CDN URLs, credit to "Photo by X on Unsplash" with UTM links, and a download-tracking ping. Pexels requires a visible link to Pexels and asks for photographer credit. Limits: Unsplash demo mode is 50 requests/hour (1,000 after a production review). Pexels is 200/hour and 20,000/month.
2. **Openverse and Wikimedia Commons** work with **no key**. Every result carries a per-image licence (CC BY, CC BY-NC, CC BY-SA, public domain, ...), the creator, and a ready-made attribution string. Licences differ per image, and both operators say they do not guarantee the licence data, so the skill has to record the licence of each image.
3. **Are.na** is the most "designerly" source (human-curated channels). The v3 `/search` endpoint is **Premium only** ($7/month or $70/year). Reading channel contents works without auth (30 reads/minute as a guest). There is an official MCP server (`https://mcp.are.na/mcp`). Images are uploaded or scraped by users, and Are.na grants no reuse licence, so they are for linking only.
4. **Harness web search** varies by harness. Claude Code's `WebSearch` returns only titles and page URLs, with no images. The OpenAI Responses `web_search` tool can return `image_result` items (`image_url`, `thumbnail_url`, `source_website_url`, caption, dimensions) at $10 per 1,000 calls. The Brave Search API has an image endpoint ($5 per 1,000 requests, with $5 of free credit each month) and an official MCP server. None of these attach licence data, so their results are arbitrary copyrighted web images: link to the source page, do not download them into the repo.
5. **Not usable**: The Bing Search APIs were retired on 11 August 2025. Google's Custom Search JSON API (which has `searchType=image`) is closed to new customers and shuts down on 1 January 2027. For Pinterest, the only general pin search (`/search/partner/pins`) is a closed beta, other search covers only the user's own pins, and the developer guidelines forbid storing API data or scraping.

**Linking vs downloading.** For a moodboard, the safe default is to *link* (store page URL, image URL, thumbnail URL, creator, and licence) and not commit image files. Unsplash goes further and *requires* hotlinking. Pixabay is the opposite: it forbids permanent hotlinking and says to download. Unsplash, Pexels, and Pixabay licences allow downloading and modifying. CC images can be downloaded if their licence terms are met. Arbitrary web, Are.na, and Pinterest images carry no licence to the agent's user.

**A normalised result** the skill could store for each image: `provider`, `id`, `page_url`, `image_url`, `thumb_url`, `width`, `height`, `alt`, `creator`, `creator_url`, `license`, `license_url`, `attribution` (rendered string), `retrieved_at`. Every source above can fill `page_url`, `image_url`, and a thumbnail. Only the stock and CC sources can fill `creator` and `license`.

## Why this matters for the skill

The workshop that inspired the skill does not search the web. Its "Add visual specificity" step names materials, typography, colour, photography, and an avoid list in words, and the next step is "Use image generation for a cohesive greenhouse direction and production-ready page assets". Its second example feeds a local moodboard file (`assets/mission-control-moodboard.png`) to the build prompt "as art direction, not as a layout to copy" ([workshop page](https://katia-agentic-frontend-workshop.openai.chatgpt.site/building-with-sites)). So a web-sourced moodboard is an addition to the source flow. It should be a reference set, not production assets, and the paragraphs below are about keeping that set legal and attributable.

## Details by source

### Unsplash API

- **Access and cost.** Free developer account, then register an app. "Initially, your application will be in demo mode and will be rate-limited to 50 requests per hour." After an approved production application the limit is 1,000 requests/hour. Requests to `images.unsplash.com` do not count. ([docs](https://unsplash.com/documentation))
- **Auth.** `Authorization: Client-ID YOUR_ACCESS_KEY` or `?client_id=` ([docs](https://unsplash.com/documentation)). Calling without a key returns `401 {"errors":["OAuth error: The access token is invalid"]}` (observed).
- **Search.** `GET https://api.unsplash.com/search/photos` with `query`, `page`, `per_page`, `order_by`, `collections`, `content_filter`, `color` (black_and_white, black, white, yellow, orange, red, purple, magenta, green, teal, blue), and `orientation` (landscape, portrait, squarish) ([docs](https://unsplash.com/documentation)). For a Visual Direction, `color` and `orientation` map directly onto palette and composition.
- **Result shape.** Each photo has `id`, `width`, `height`, `color` (hex), `blur_hash`, `description`, `alt_description`, `user` (`name`, `username`, `links.html`), `urls` (`raw`, `full`, `regular` 1080w, `small` 400w, `thumb` 200w), and `links` (`html`, `download`, `download_location`) ([docs](https://unsplash.com/documentation)).
- **Obligations (API Guidelines).** Use the returned `photo.urls` (hotlink) for every use. Call `download_location` when the app does something "similar to a download". Attribute Unsplash and the photographer with a profile link carrying `?utm_source=your_app_name&utm_medium=referral`. Keep the keys secret ([guidelines](https://help.unsplash.com/en/articles/2511245-unsplash-api-guidelines), [attribution](https://help.unsplash.com/en/articles/2511315-guideline-attribution), [hotlinking](https://help.unsplash.com/api-guidelines/guideline-hotlinking-images)). When resizing, keep the `ixid` parameter ([docs](https://unsplash.com/documentation)).
- **Licence.** "Unsplash grants you an irrevocable, nonexclusive, worldwide copyright license to download, copy, modify, distribute, perform, and use images from Unsplash for free, including for commercial purposes, without permission from or attributing the photographer or Unsplash", except to "replicate a similar or competing service". Images "cannot be sold without significant modification". (The live [unsplash.com/license](https://unsplash.com/license) page served a JavaScript proof-of-work wall to curl. I read the [Wayback Machine 2024 copy](https://web.archive.org/web/2024/https://unsplash.com/license).) The API guideline notes that the licence does not require attribution but the API does ([attribution](https://help.unsplash.com/en/articles/2511315-guideline-attribution)).
- **Open question.** The guidelines say "The API is to be used for non-automated, high-quality, and authentic experiences" and list "data mining" and "training AI models" as things to avoid ([guideline](https://help.unsplash.com/api-guidelines/guideline-high-quality-authentic-experiences)). An agent that searches on the user's behalf and shows a handful of credited images is close to the intended use, but whether an agent counts as "non-automated" is **not verified**. Ask `api@unsplash.com` before shipping this as a default.

### Pexels API

- **Access and cost.** "Anyone with a Pexels account can request an API key, which you will receive instantly." Header: `Authorization: YOUR_API_KEY`. Default limit: "200 requests per hour and 20,000 requests per month". Higher or unlimited limits are free if you meet the API terms ([docs](https://www.pexels.com/api/documentation/)). Calling without a key returns `401 Missing API key` (observed).
- **Search.** `GET https://api.pexels.com/v1/search` with `query`, `orientation` (landscape, portrait, square), `size`, `color` (named colours **or any hex code**), `locale`, `page`, `per_page` (max 80) ([docs](https://www.pexels.com/api/documentation/)). The hex `color` filter can take a Visual Direction palette directly.
- **Result shape.** `id`, `width`, `height`, `url` (Pexels page), `photographer`, `photographer_url`, `photographer_id`, `avg_color`, `src` (`original`, `large2x`, `large`, `medium`, `small`, `portrait`, `landscape`, `tiny`), `alt` ([docs](https://www.pexels.com/api/documentation/)).
- **Obligations.** "Whenever you are doing an API request make sure to show a prominent link to Pexels". "Always credit our photographers when possible", for example "Photo by John Doe on Pexels" with a link to the photo page ([docs](https://www.pexels.com/api/documentation/)). The docs do not mention hotlinking either way.
- **Licence.** "All photos and videos on Pexels are free to use. Attribution is not required." You may modify them. You may not show identifiable people in a bad light, sell unaltered copies, imply endorsement, redistribute on other stock or wallpaper platforms, or use them in a trademark ([licence](https://www.pexels.com/license/)).
- **Source note.** Both Pexels pages are behind a Cloudflare challenge for curl. I read Wayback copies: [docs 2026-12-12](https://web.archive.org/web/20261212172521/https://www.pexels.com/api/documentation/) and [licence 2026-12-14](https://web.archive.org/web/20261214222454/https://www.pexels.com/license/).

### Pixabay API (contrast case)

- Free key (shown after login). "By default, you can make up to 100 requests per 60 seconds." "Requests must be cached for 24 hours", and "the API is made for real human requests; do not send lots of automated queries" ([docs](https://pixabay.com/api/docs/)).
- **Hotlinking is the reverse of Unsplash:** "permanent hotlinking of images (using Pixabay URLs in your app) is not allowed. If you intend to use the images, please download them to your server first." `webformatURL` is "valid for 24 hours" ([docs](https://pixabay.com/api/docs/)).
- Result fields include `pageURL`, `previewURL` (150px), `webformatURL` (640px), `largeImageURL`, `imageWidth`, `imageHeight`, `tags`, `user`, `user_id` ([docs](https://pixabay.com/api/docs/)). Attribution request: "show your users where the images and videos are from, whenever search results are displayed".

### Openverse (CC search across Flickr, Wikimedia, museums)

- **Access.** Keyless. Anonymous limits observed in response headers: `x-ratelimit-limit-anon_burst: 100/min` and `x-ratelimit-limit-anon_sustained: 1000/day`. Registering gives "slightly higher limits". Pagination depth is capped and scraping is disallowed ([API schema](https://api.openverse.org/v1/schema/)). Openverse returned a Cloudflare challenge to a browser-like User-Agent but answered a descriptive one (observed).
- **Search.** `GET https://api.openverse.org/v1/images/?q=...` with filters including `license` and `license_type` (`all`, `all-cc`, `commercial`, `modification`) ([API schema](https://api.openverse.org/v1/schema/)).
- **Result shape (observed).** `title`, `foreign_landing_url`, `url`, `creator`, `creator_url`, `license`, `license_version`, `license_url`, `provider`, `attribution` (a full ready-made credit sentence), `width`, `height`, `thumbnail`, `tags`.
- **Licence caveat.** Openverse "does not verify its licensing status ... You are responsible for independently verifying whether you have the right to use the content" ([terms](https://docs.openverse.org/terms_of_service.html)).

### Wikimedia Commons

- **Access.** Keyless MediaWiki API, for example `action=query&generator=search&gsrnamespace=6&prop=imageinfo&iiprop=url|extmetadata&iiurlwidth=400`. It returns `url`, `thumburl`, `descriptionurl`, and `extmetadata` with `Artist`, `LicenseShortName`, `LicenseUrl`, `AttributionRequired` (observed). Clients must send a descriptive User-Agent with contact details "or they may be blocked without notice" ([User-Agent policy](https://foundation.wikimedia.org/wiki/Policy:Wikimedia_Foundation_User-Agent_Policy)).
- **Licence.** Each file has its own licence. Some need attribution, some need the licence named, and some need share-alike. "The Wikimedia Foundation does not provide any warranty regarding the copyright status or correctness of licensing terms" ([Commons: Reusing content](https://commons.wikimedia.org/wiki/Commons:Reusing_content_outside_Wikimedia)).

### Are.na

- **API.** v3 REST at `https://api.are.na`, OpenAPI at [api.are.na/v3/openapi.json](https://api.are.na/v3/openapi.json). Bearer personal access token or OAuth2. Rate tiers in reads/minute: Guest 30, Free 120, Premium 300, Supporter 600. "This API is intended for building applications that integrate with Are.na, not for scraping or bulk data collection" ([API docs](https://www.are.na/developers/explore)).
- **Search is paid.** `/v3/search` is "**Premium Only**: This endpoint requires a Premium subscription". It supports `type=Image` ([OpenAPI](https://api.are.na/v3/openapi.json)). Unauthenticated calls returned 401 (observed). Premium is "$70 / year, $7 / month" ([are.na/about](https://www.are.na/about)). Workaround: `GET /v3/channels/{slug}/contents` works without auth, so the agent can read known channels for free (observed). The legacy `GET /v2/search/channels?q=` also still answered without auth, but it is undocumented in the v3 docs, so **do not depend on it**.
- **Result shape.** An Image block has `title`, `user`, `source` (`url`, `title`, `provider`) for scraped images, and `image` with `src` (original), `alt_text`, `width`, `height`, `blurhash`, plus `small`, `medium`, `large`, `square` versions with `src` and `src_2x` ([OpenAPI](https://api.are.na/v3/openapi.json), observed).
- **Agent tooling.** Official MCP server at `https://mcp.are.na/mcp` with OAuth, plus setup instructions for Claude Code (`claude mcp add --transport http --scope user arena https://mcp.are.na/mcp`), Codex, Cursor, and ChatGPT ([aredotna/mcp](https://github.com/aredotna/mcp)). Also an official CLI and SDK ([aredotna repos](https://github.com/aredotna)).
- **Licence.** Users warrant that they hold rights to what they post, and they grant Are.na a licence "in connection with providing the Service". Nothing is granted to third parties ([terms](https://www.are.na/terms)). Link to the block or source. Do not download.

### Pinterest API v5

- App access needs a reviewed "Trial access" application ([set up app](https://developers.pinterest.com/docs/getting-started/set-up-app/)).
- `/search/pins` and `/search/boards` search only the "operation user_account" (the token owner's own content). `/search/partner/pins` ("top 10 Pins by a given search term") is "in beta and not available to all apps" ([OpenAPI v5.32.0](https://github.com/pinterest/api-description/blob/main/v5/openapi.json)). Restricted or closed beta endpoints need a Pinterest representative to grant access ([beta features](https://developers.pinterest.com/docs/getting-started/using-beta-and-restricted-features/)).
- Guidelines: "you may not store any information accessed through any Pinterest Materials including the API". They also ban scraping and using Pinterest materials to train AI models ([developer guidelines](https://policy.pinterest.com/en/developer-guidelines)).
- Conclusion: in practice, not available for general moodboard search.

### Google and Bing image search

- **Google Custom Search JSON API:** supports `searchType=image` and a `rights` filter (`cc_publicdomain`, `cc_attribute`, ...) ([cse.list](https://developers.google.com/custom-search/v1/reference/rest/v1/cse/list)). But it "is closed to new customers", and existing customers "have until January 1, 2027 to transition". Pricing was 100 free queries/day, then $5 per 1,000 ([overview](https://developers.google.com/custom-search/v1/overview)).
- **Bing Search APIs** were "retired on August 11, 2025". Microsoft points to "Grounding with Bing Search" inside Azure AI Agents ([Microsoft lifecycle](https://learn.microsoft.com/en-us/lifecycle/announcements/bing-search-api-retirement)). I did not check whether that grounding returns image results.

### Harness and hosted web search

- **Claude Code `WebSearch`:** "returns result titles and URLs. It doesn't fetch the result pages." The backend "is not configurable. To search with a different provider, add an MCP server" ([tools reference](https://code.claude.com/docs/en/tools-reference)). The underlying Claude API web search tool returns `url`, `title`, `page_age`, and `encrypted_content`, and costs "$10 USD per 1,000 searches" plus tokens ([web search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)). Claude Code's `Read` tool can *view* a downloaded PNG, JPEG, GIF, or WebP ([tools reference](https://code.claude.com/docs/en/tools-reference)), so an agent can fetch a thumbnail to a temp file to judge fit before keeping a link.
- **OpenAI Responses `web_search`:** with `search_content_types: ["image", "text"]`, `image_settings.max_results`, and `include: ["web_search_call.results"]`, it returns `image_result` items with `image_url`, `source_website_url`, `thumbnail_url`, `caption`, `image_width/height`, and `thumbnail_width/height` ([web search guide](https://developers.openai.com/api/docs/guides/tools-web-search)). Price: "Web search (incl. images) $10.00 / 1k calls" plus content tokens ([pricing](https://developers.openai.com/api/docs/pricing)). The Codex CLI has a `web_search` mode (`disabled | cached | indexed | live`, default `cached`) ([Codex config reference](https://developers.openai.com/codex/config-reference)). **Not verified:** whether Codex's built-in tool exposes image results to the agent.
- **Brave Search API:** `GET https://api.search.brave.com/res/v1/images/search` with the header `X-Subscription-Token`. The Search plan is "$5 per 1,000 requests" and "Includes $5 in free credits every month". Storing results needs a custom plan ("search with storage rights") ([brave.com/search/api](https://brave.com/search/api/)). Result type `image_result` has `title`, `url` (source page), `source`, `thumbnail.src/width/height`, `properties.url` (full image), `properties.placeholder`, `width/height`, and `confidence` ([official MCP server types](https://github.com/brave/brave-search-mcp-server/blob/main/src/tools/images/types.ts)). The official MCP server exposes this as `brave_image_search` ([README](https://github.com/brave/brave-search-mcp-server)).
- **pi (this harness):** the session exposed only read, bash, edit, and write, so any search goes through `curl` to one of the APIs above (observed in this session).

## Licensing: linking vs downloading, summarised

| Source | Licence of the image | Link / hotlink | Download into the project |
|---|---|---|---|
| Unsplash (API) | Unsplash Licence, free incl. commercial | **Required** for API use | Allowed by the licence. The API wants a `download_location` ping |
| Pexels (API) | Pexels Licence, free incl. commercial | Not addressed in the docs | Allowed by the licence |
| Pixabay (API) | Pixabay Content Licence | Temporary only. Permanent hotlinking forbidden | **Required** for lasting use |
| Openverse, Commons | Per-image CC or PD, unverified by operator | Fine with credit | Only on that licence's terms (BY, SA, NC, ND) |
| Are.na | None granted to third parties | Link to the block or source | No |
| Pinterest | None, and storing API data is forbidden | Not usable | No |
| OpenAI / Brave / Google web image results | Unknown, assume all rights reserved | Link to `source_website_url` or page URL | No |

Whether hotlinking or embedding a third-party image itself infringes copyright depends on the jurisdiction. I did not verify the case law, so this table follows each provider's own terms only. It is not legal advice.

## Suggested moodboard record

```yaml
- provider: unsplash          # unsplash | pexels | openverse | commons | arena | web
  id: eOLpJytrbsQ
  page_url: https://unsplash.com/photos/eOLpJytrbsQ
  image_url: https://images.unsplash.com/photo-...?ixid=...&w=1080
  thumb_url: https://images.unsplash.com/photo-...?ixid=...&w=200
  width: 4000
  height: 3000
  alt: man in black crew neck t-shirt drinking coffee
  creator: Jeff Sheldon
  creator_url: https://unsplash.com/@ugmonk?utm_source=visual-direction&utm_medium=referral
  license: Unsplash License    # or CC BY 2.0, or "unknown"
  license_url: https://unsplash.com/license
  attribution: Photo by Jeff Sheldon on Unsplash
  why: fogged glass, warm side light   # ties the image to a line of the Visual Direction
  retrieved_at: 2026-12-15
```

The `why` field is a suggestion, not something any API returns. It ties each reference to a named quality in the brief, so the moodboard supports the text and does not replace it.

## Unverified or open

- Whether an agent-driven search counts as "non-automated" under Unsplash's API guidelines.
- Whether Codex's built-in `web_search` (not the Responses API) surfaces `image_result` items.
- Whether Azure "Grounding with Bing Search" returns images.
- Pexels' wider API terms page (beyond the docs and licence) was not read. The docs and licence pages themselves were read from Wayback copies because of a Cloudflare challenge.
- The Unsplash licence text comes from a 2024 Wayback snapshot. The live page could not be fetched with curl.
- The Are.na v2 search endpoint answered without auth but is not in the current docs. Its status is unknown.

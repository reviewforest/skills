---
name: reviewforest-widgets
description: Display your ReviewForest reviews on your website. Embed an official ReviewForest widget with a small code snippet, or fetch review data from the ReviewForest API to render a fully custom design. Use when someone wants to show ReviewForest reviews, ratings, or tree counters on their site.
---

# ReviewForest Widget Integration

Show ReviewForest reviews on any website. Confirm the approach (default: **widget embed**) and collect the prerequisite:

1. **Widget embed (recommended)** — works with any site, custom (React, Vue, Next.js) or CMS (WordPress, Squarespace, Wix). The user creates a widget at https://app.reviewforest.org/website-widgets/add (existing ones: https://app.reviewforest.org/website-widgets/installed) and gives you the embed snippet or its UUID. See **Approach 1**.
2. **Custom rendering via API** — for a fully custom design without external JavaScript. The user also creates a widget in the dashboard and gives you its UUID; its reviews and totals need no API key. Only extra forest data, such as per-platform scores, needs a **Website-Widgets** API key, used on the server or at build time. See **Approach 2** and [references/api.md](references/api.md).

## Approach 1: Widget Embed (Recommended)

### Embed Snippet

The snippet consists of two parts — a script tag (included once) and a div for each widget:

```html
<script src="https://widgets.reviewforest.org/main.js" defer></script>
<div class="reviewforest-app-WIDGET_UUID_HERE"></div>
```

If the user only provides the UUID, build the snippet above with it.

### Widget Types and Placement

| Widget | Supports Floating | Placement Notes |
|--------|:-----------------:|-----------------|
| Testimonials carousel | No | Needs a wide container — use a full-width or centered container (like Bootstrap/Tailwind `container`). Avoid narrow fixed-width parents. |
| Review list | No | Large widget, like the carousel: give it a wide container. |
| Review forest page | No | Full-page widget. Give it maximum width — ideally no container constraints, or only a centered container. |
| Review score badge | Yes | See floating vs fixed position below. Single forests only |
| Tree counter badge | Yes | See floating vs fixed position below |
| 2-in-1 badge | Yes | See floating vs fixed position below. Single forests only |
| Mini review score | No | Compact — place inline where user wants. Single forests only |
| Mini tree counter | No | Compact — place inline where user wants |

All widgets adapt to their parent's width, but the large ones look poor in narrow containers.

### Floating vs Fixed Position

Badge widgets support two behaviors, set in the dashboard. Ask the user which one they chose:

- **Floating:** place the `<div>` right before `</body>`; the badge floats in a bottom corner of the window (left or right, set in the dashboard).
- **Fixed position:** place the `<div>` exactly where the user wants it in the layout.

### Multiple Widgets

Include the script tag only once. Add multiple `<div>` elements with different UUIDs:

```html
<script src="https://widgets.reviewforest.org/main.js" defer></script>
<div class="reviewforest-app-UUID_1"></div>
<div class="reviewforest-app-UUID_2"></div>
```

### Content Security Policy

If the site sends a Content Security Policy, add these sources without removing existing ones:

- `script-src`: `https://widgets.reviewforest.org` (with a nonce and `'strict-dynamic'`, put the site's nonce on the widget `<script>` tag instead)
- `connect-src`: `https://api.reviewforest.org`, `https://cdn.comvi.io`
- `img-src`: `https://widgets.reviewforest.org`, `https://api.reviewforest.org` and the reviewer photo hosts `https://*.googleusercontent.com`, `https://*.ggpht.com`, `https://*.fbcdn.net`, `https://*.fbsbx.com`

If you add a directive the policy doesn't have yet, start it with the `default-src` sources so the site's own scripts, requests and images keep loading. Widgets still on version 1.0 inject inline styles: update them to 2.0 in the dashboard where it's available rather than loosening the policy. The review forest page widget also loads a Mapbox map; check the console for blocked requests.

## Approach 2: Custom Rendering via API

Fetch the data from the ReviewForest API and render it in the user's framework, without external scripts.

### Step 1: Fetch Data

**Public pages (default, no API key).** Use the two keyless widget routes; they allow CORS, so the browser can call them. The widget's dashboard settings decide which reviews appear, and reviews whose reviewer asked to be anonymized are left out:

- `GET https://api.reviewforest.org/v1/widgets?uuids={uuid}` returns `{ count, data: [widget] }` with `widget.forestId` and `widget.data`: `score`, `reviewAmountOnPlatform` (the review count the badges show; `reviewAmount` counts only the reviews imported into ReviewForest), `totalTreeAmount`, `slug`, `displaySettings`, and `platforms[]` for single forests. An unknown or deleted UUID answers `200` with an empty `data`: render nothing. Each call counts as an impression of the widget, so don't poll it.
- `GET https://api.reviewforest.org/v1/widgets/{uuid}/reviews` returns the reviews the widget shows, paged with the widget's own page size: `name`, `score`, `date`, `text`, `texts[]`, `ratings[]`, `title`, `platformType`, `profilePicture`, `url`, each only when set.

Use these for every public page, also when it is rendered on the server or at build time.

**Extra forest data (server or build time only).** Only when the page needs something the widget routes don't return, such as per-platform scores and names or tree counts by period, or for views behind a login. These routes need a **Website-Widgets** key: at https://app.reviewforest.org/integrations/public-api the user clicks **Create new key** and sets **Type of data access** to **Website-Widgets** (the default is Read-only); the account has to be activated first. Send it as the header `apikey: YOUR_API_KEY` from the server or the build, never from the browser, and pass on only the fields the page shows.

- `GET /v1/forests/{forestId}` (use `widget.forestId`; `GET /v1/forests?pageSize=100` lists all forests) returns `name`, `slug`, `score` (a string, e.g. "4.8"), `reviewAmountOnPlatform`, `totalTreeAmount`, `reviewTreeAmount`, `additionalTreeAmount`, `treeNumbers` by period, and `platforms[]` with `type`, `typeDisplayName`, `name` (the listing name, not the platform), `score` and `reviewAmountOnPlatform`. Brand forests (`type: "brand"`) have no `platforms`; theirs sit under `channels[]`, one forest object per channel.
- `GET /v1/forests/{forestId}/reviews` is the forest's review list with plain `text` only, for views behind a login.
- `GET /v1/forests/{forestId}/trees` lists tree records (`review` or `additionalTree`, with `plantingProject` and `pageTreeUrl`). On a public page show trees only as counts or with their date and planting project; this feed's reviewer details belong behind a login, because it can still carry copies of anonymized reviews and trees that are not settled yet.

**What the Website-Widgets key can read:** only these forest routes and the widget routes, read-only, for **every** forest in the account. It can't write or read invoices or user data, and the responses leave out email addresses, billing references and Google/Facebook tokens; everything else becomes public if the key ends up in a page. Never put a **Read-only** or **Full access** key into frontend code; if you're not sure which type a key has, ask. Details: [references/api.md](references/api.md#the-website-widgets-key).

### Step 2: Render

Build the UI with the fetched data, in the user's framework and following the project's existing patterns: components in React, templates in Vue, semantic markup with minimal JavaScript for static HTML.

**Security:** names and review texts are user-generated content from external platforms. Never render them via `innerHTML` or anything else that allows HTML injection; use `textContent`, `{{ }}` in Vue or `{}` in JSX. Structured review text may contain basic HTML: render it as plain text, or sanitize it first with a library like [DOMPurify](https://github.com/cure53/DOMPurify) before `v-html` or `dangerouslySetInnerHTML`.

- **Links and photos:** accept only `http:` and `https:` URLs for `url` and `profilePicture` before using them in `href` or `src`, and leave them out otherwise; escaping does not make a URL safe. For example `const safeUrl = v => { try { const u = new URL(v); return ['http:', 'https:'].includes(u.protocol) ? u.href : null; } catch { return null; } };`
- **Display settings:** apply `displaySettings` like the embed widgets: initials only when `showReviewerInitialOnly` is true, no text and stars when `showReviewTextAndScore` is false. The API returns full names either way.
- **Star ratings:** 1-5 per review, sometimes with a decimal (render partial stars or round); render stars only when `Number.isFinite(score)`.
- **Errors:** check `res.ok` and that the widget lookup isn't empty; on error hide the section rather than rendering `undefined`.
- **Caching:** on static or SSR frameworks (Next.js, Astro, Nuxt) fetch at build time or on the server and revalidate periodically; on pure client-side sites a short `sessionStorage` cache avoids refetching on each navigation.
- **Forest link:** always link to the forest page `https://reviewforest.org/{slug}`.
- **Content Security Policy:** allow `https://api.reviewforest.org` for connections, the photo hosts from Approach 1 for images, and `https://www.google.com` plus `https://*.gstatic.com` for the logo service below.

### Review Text Structure

Reviews from the widget feed and the tree feed come in two formats (`/forests/{forestId}/reviews` returns plain `text` only):

- **Simple:** `text` holds the whole review text; it can be missing.
- **Structured:** `texts[]` and/or `ratings[]` break the review down by topic; combine both if present. Items usually are `{ id, text }`, where `text` may contain basic HTML (sanitize it); a few Kununu items are plain strings, render those as they are. If neither array has entries, use `text`.

Topic keys and their display labels: [references/api.md](references/api.md).

### Platforms

Prefer the API's `platforms[].typeDisplayName` for the platform name, not `platforms[].name` (the business listing). For logos use Google's favicon service, `https://www.google.com/s2/favicons?domain=DOMAIN&sz=SIZE`. For a `platformType` not in this table, capitalize the raw value; the list grows over time.

| Type | Display Name | Domain |
|------|-------------|--------|
| `google` | Google | google.com |
| `facebook` | Facebook | facebook.com |
| `trustpilot` | Trustpilot | trustpilot.com |
| `amazon` | Amazon | amazon.com |
| `kununu` | Kununu | kununu.com |
| `glassdoor` | Glassdoor | glassdoor.com |
| `applepodcasts` | Apple Podcasts | podcasts.apple.com |
| `g2` | G2 | g2.com |
| `gartner` | Gartner | gartner.com |
| `provenexpert` | ProvenExpert | provenexpert.com |
| `appleappstore` | App Store | apps.apple.com |
| `googleplaystore` | Google Play | play.google.com |
| `trustedshops` | Trusted Shops | trustedshops.com |
| `reviewforest` | ReviewForest | reviewforest.org |
| `omr` | OMR | omr.com |
| `tripadvisor` | Tripadvisor | tripadvisor.com |

### Example (Reference Only)

A minimal reference for the API usage. Do not copy-paste; adapt it to the user's framework and project.

```javascript
const API = 'https://api.reviewforest.org/v1';

// Public page: keyless widget routes, with the UUID of a widget the user created.
async function loadWidgetReviews(widgetUuid) {
  const getJson = async (url) => {
    const res = await fetch(url);
    if (!res.ok) throw new Error(`ReviewForest API ${res.status}`); // caller hides the section
    return res.json();
  };
  const { data: [widget] } = await getJson(`${API}/widgets?uuids=${encodeURIComponent(widgetUuid)}`);
  if (!widget) return null; // unknown or deleted UUID
  const { data: reviews } = await getJson(`${API}/widgets/${encodeURIComponent(widgetUuid)}/reviews`);
  return { widget, reviews };
}

// Optional extra forest data, on the server or at build time only:
// const forest = await fetch(`${API}/forests/${widget.forestId}`, { headers: { apikey: process.env.RF_API_KEY } }).then(r => r.json());
```

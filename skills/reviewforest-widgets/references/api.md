# ReviewForest API Reference

Base URL: `https://api.reviewforest.org`

Full interactive documentation: https://reviewforest.org/apidoc/ | Swagger: https://reviewforest.org/apidoc/swagger.json

## Authentication

The forest endpoints in this reference require the `apikey` header:

```
apikey: YOUR_API_KEY
```

### The Website-Widgets key

Create the key at https://app.reviewforest.org/integrations/public-api with the access type **Website-Widgets** (API scope `website-display`; the default is Read-only, and the account has to be activated first). The key list shows each key's type in the **Data access** column.

A Website-Widgets key can only read, and only these seven routes:

| Route | Returns |
|-------|---------|
| `GET /v1/forests` | all review forests in the account |
| `GET /v1/forests/{forestId}` | one forest with its platforms |
| `GET /v1/forests/{forestId}/reviews` | a forest's reviews |
| `GET /v1/forests/{forestId}/trees` | a forest's planted trees |
| `GET /v1/widgets` | the account's widgets and their settings |
| `GET /v1/widgets/{uuid}` | one widget's settings and summary data |
| `GET /v1/widgets/{uuid}/reviews` | the reviews one widget shows, after its dashboard filters. Public: it answers without any key |

Every other route that needs a key answers `401` or `403`, and methods other than `GET` get `403`. Two widget routes answer without any key; see [Keyless widget routes](#keyless-widget-routes).

The responses leave out email addresses, billing and subscription references, the access tokens and owner details of connected Google and Facebook accounts, and the tree fields `invoiceNumber` and `unPaid`. Everything else these routes return is readable for **every** forest in the account, including platform listing IDs (`platforms[].keys`), widget settings, the account's company ID, plan and subscription status, and each forest's planting limit. So keep the key on the server or in the build, and create a separate key for the website so it can be deleted on its own. Never put a **Read-only** or **Full access** key into frontend code: those also read invoices and account details, and Full access can change data.

### Set your own User-Agent

In server-side code, always send a descriptive `User-Agent` header instead of the HTTP library's default:

```python
req = urllib.request.Request(url, headers={"apikey": API_KEY, "User-Agent": "my-website/1.0"})
```

`api.reviewforest.org` sits behind Cloudflare, which can reject generic library defaults such as `Python-urllib/3.x` with HTTP 403 and the body `error code: 1010`. That response comes from Cloudflare, not the API, so it is not a key or scope problem.

## Pagination

The forest list endpoints support pagination via query parameters:

| Parameter | Type | Default | Values |
|-----------|------|---------|--------|
| `pageSize` | number | `10` | `10`, `15`, `20`, `25`, `50`, `100` |
| `page` | number | `1` | any positive integer |

Paginated responses include:

```json
{
  "query": { "pageSize": 10, "page": 1, "sortBy": "...", "order": "..." },
  "count": 95,
  "data": [...]
}
```

`count` is the total number of items. Use `count` and the `pageSize` from the response's `query` to calculate total pages. The widget review feed (`GET /v1/widgets/{uuid}/reviews`) uses the widget's own reviews-per-page setting when you don't pass `pageSize`, so take the page size from its response too, never assume 10.

---

## GET /v1/forests

List all forests for the authenticated account.

When letting a user choose a forest, request `pageSize=100` first. If `count` is still larger than the number of returned items, fetch additional pages until you have the full list.

**Query Parameters:**

| Parameter | Type | Default | Values |
|-----------|------|---------|--------|
| `sortBy` | string | `createdAt` | `additionalTreeAmount`, `createdAt`, `name`, `score`, `reviewAmount`, `reviewTreeAmount`, `totalTreeAmount` |
| `order` | string | `desc` | `asc`, `desc` |
| `pageSize` | number | `10` | `10`, `15`, `20`, `25`, `50`, `100` |
| `page` | number | `1` | any positive integer |
| `platformTypes` | string | _(omit)_ | comma-separated platform types; omit to include all. Values must be valid platform types — passing `all` returns `400` |

**Response:**

```json
{
  "query": { "sortBy": "createdAt", "order": "desc", "pageSize": 10, "page": 1 },
  "count": 2,
  "data": [
    {
      "id": "608a814677b4f80db24913a2",
      "name": "My Business",
      "type": "single",
      "category": "business",
      "slug": "my-business",
      "slugId": "123456",
      "active": true,
      "score": "4.8",
      "reviewAmount": 120,
      "reviewAmountOnPlatform": 3193,
      "totalTreeAmount": 142,
      "reviewTreeAmount": 120,
      "additionalTreeAmount": 22,
      "plantingReviewLimit": -1,
      "isPlantingTrees": false,
      "treeNumbers": {
        "thisPeriod": 5,
        "thisWeek": 3,
        "thisMonth": 12,
        "thisYear": 85,
        "lastPeriod": 0,
        "lastWeek": 4,
        "lastMonth": 15,
        "lastYear": 57
      },
      "displaySettings": {
        "allowDownloadingTreeCertificate": false,
        "showTreeAges": true,
        "showReviewerInitialOnly": false,
        "showReviewTextAndScore": true,
        "useFormalAddressing": false,
        "logo": "https://..."
      },
      "plantingProjects": [
        { "projectId": 2, "trees": 128 },
        { "projectId": 1, "trees": 14 }
      ],
      "platforms": ["platformId1", "platformId2"],
      "platformsOrder": ["google", "facebook"],
      "pinnedPlatform": "google",
      "projectId": 4,
      "createdAt": "2024-01-15T10:00:00.000Z",
      "updatedAt": "2025-12-20T14:30:00.000Z"
    }
  ]
}
```

Note: In the list endpoint, `platforms` contains an array of platform IDs (strings), not full platform objects. Use `GET /v1/forests/{forestId}` for detailed platform info.

---

## GET /v1/forests/{forestId}

Get detailed forest data including full platform information.

**Response** (returns the forest object directly, not wrapped in an array):

```json
{
  "id": "608a814677b4f80db24913a2",
  "name": "My Business",
  "type": "single",
  "category": "business",
  "slug": "my-business",
  "slugId": "123456",
  "active": true,
  "score": "4.8",
  "reviewAmount": 120,
  "reviewAmountOnPlatform": 3193,
  "totalTreeAmount": 142,
  "reviewTreeAmount": 120,
  "additionalTreeAmount": 22,
  "plantingReviewLimit": -1,
  "isPlantingTrees": false,
  "treeNumbers": {
    "thisPeriod": 5,
    "thisWeek": 3,
    "thisMonth": 12,
    "thisYear": 85,
    "lastPeriod": 0,
    "lastWeek": 4,
    "lastMonth": 15,
    "lastYear": 57
  },
  "displaySettings": {
    "allowDownloadingTreeCertificate": false,
    "showTreeAges": true,
    "showReviewerInitialOnly": false,
    "showReviewTextAndScore": true,
    "useFormalAddressing": false,
    "logo": "https://..."
  },
  "plantingProjects": [
    { "projectId": 2, "trees": 128 },
    { "projectId": 1, "trees": 14 }
  ],
  "platforms": [
    {
      "id": "platformId1",
      "type": "google",
      "typeDisplayName": "Google",
      "name": "My Business on Google",
      "active": true,
      "score": "4.9",
      "reviewAmount": 80,
      "reviewAmountOnPlatform": 3181,
      "reviewTreeAmount": 80,
      "isPlantingTrees": true,
      "keys": {
        "placeId": "ChIJ..."
      },
      "reviewNumbers": {
        "total": 80,
        "thisWeek": 2,
        "thisMonth": 8,
        "thisYear": 55
      },
      "lastCrawlingTimestamp": 1703001600,
      "lastReviewDate": "2025-12-18T09:00:00.000Z",
      "createdAt": "2024-01-15T10:00:00.000Z",
      "updatedAt": "2025-12-20T14:30:00.000Z"
    }
  ],
  "platformsOrder": ["google", "facebook"],
  "pinnedPlatform": "google",
  "projectId": 4,
  "createdAt": "2024-01-15T10:00:00.000Z",
  "updatedAt": "2025-12-20T14:30:00.000Z"
}
```

Key notes:
- `platforms[].name` is the business listing name on that platform, NOT the platform display name. Use `platforms[].typeDisplayName` for the human-readable platform name.
- `score` is a string (e.g. "4.8"), not a number.
- `category`: "business", "employee", "product", "application", or null (for brand forests).
- `type`: "single" (regular forest) or "brand" (brand forest combining multiple forests). **Brand forests have no `platforms`/`platformsOrder`** — instead they return a `channels[]` array, where each channel is itself a forest object (with its own `platforms[]`). Guard for `platforms` being absent before iterating it.
- `reviewAmount` — reviews imported into ReviewForest; `reviewAmountOnPlatform` — total reviews on the source platform(s). Both exist at forest level and per platform.
- `plantingReviewLimit`: -1 means unlimited.
- `displaySettings.showReviewerInitialOnly` and `displaySettings.showReviewTextAndScore` are the customer's choices for how reviews appear. The embed widgets show initials instead of the full name when the first is true, and hide review text and stars when the second is false. The API returns full names and texts either way, so custom rendering has to apply both settings itself.
- `displaySettings.logo` — URL of the customer's logo for their forest page (the API already resolves it to the page-logo version), or `null`. Use the string as-is.
- `platforms[].keys` — platform-specific identifiers. Different per platform type: `placeId` (Google), `companyWebsite` (Trustpilot), `fbPageId` (Facebook), etc.

---

## GET /v1/forests/{forestId}/reviews

List reviews for a forest.

**Query Parameters:**

| Parameter | Type | Default | Values |
|-----------|------|---------|--------|
| `sortBy` | string | `date` | `date`, `name` |
| `order` | string | `desc` | `asc`, `desc` |
| `pageSize` | number | `10` | `10`, `15`, `20`, `25`, `50`, `100` |
| `page` | number | `1` | any positive integer |
| `showReviewOnlyWithText` | boolean | `false` | `true`, `false` — filter to only return reviews that have text |

**Response:**

```json
{
  "query": { "sortBy": "date", "order": "desc", "pageSize": 10, "page": 1, "showReviewOnlyWithText": false },
  "count": 95,
  "data": [
    {
      "name": "John D.",
      "score": 5,
      "text": "Excellent service and great to see trees being planted!",
      "date": "2025-12-15T10:30:00.000Z",
      "platformType": "google",
      "url": "https://reviewforest.org/my-business?review=6756c0f9b9052872cc902dcc"
    }
  ]
}
```

Key notes:
- Each review has only `{ name, score, text, date, platformType, url }`; `name`, `score` and `text` can be missing. `url` links to the review on the ReviewForest forest page.
- Plain `text` only, no `title` and no `texts[]`/`ratings[]`. For Kununu, Glassdoor and G2 the text is flattened, shortened or empty, and OMR reviews have structured text only; the structured form comes with `GET /v1/widgets/{uuid}/reviews` and review trees.
- `showReviewOnlyWithText=true` counts structured text as text, so a review can still arrive without `text`; skip those in your code too.
- `score` is 1 to 5 and can have a decimal (OMR: halves like 4.5) or be missing on a few imported reviews; render stars only when `Number.isFinite(score)`.
- This is the forest's review list, for views behind a login; public pages use [the widget review feed](#keyless-widget-routes).

---

## GET /v1/forests/{forestId}/trees

List a forest's tree records. The list can include trees that are not settled yet, and with a Website-Widgets key the response doesn't show that status (`unPaid` is stripped), so take planted totals from the forest's aggregate counts and don't label a single row as a confirmed planting.

**Query Parameters:**

| Parameter | Type | Default | Values |
|-----------|------|---------|--------|
| `sortBy` | string | `date` | `date`, `name` |
| `order` | string | `desc` | `asc`, `desc` |
| `pageSize` | number | `10` | `10`, `15`, `20`, `25`, `50`, `100` |
| `page` | number | `1` | any positive integer |

**Response:**

```json
{
  "query": { "sortBy": "date", "order": "desc", "pageSize": 10, "page": 1 },
  "count": 129,
  "data": [
    {
      "id": "6757947854f359ac56bcc52e",
      "forestId": "5e6f68a238fda2b2bff9692a",
      "name": "Tenna Mouritzen",
      "date": "2024-12-09T12:05:45.000Z",
      "score": 5,
      "title": "5 stars from me",
      "text": "Great service!",
      "type": "review",
      "platformType": "trustpilot",
      "url": "https://www.trustpilot.com/reviews/...",
      "pageTreeUrl": "https://reviewforest.org/demo-page?review=...",
      "plantingProject": "Eden: People+Planet",
      "plantingProjectId": 2,
      "uniqueId": "6756c0f9b9052872cc902dcc"
    },
    {
      "id": "66794df0c140d280933f062e",
      "forestId": "5e6f68a238fda2b2bff9692a",
      "name": "Noel Smith",
      "date": "2024-06-24T10:44:01.000Z",
      "type": "additionalTree",
      "occasion": "Business Celebration",
      "pageTreeUrl": "https://reviewforest.org/demo-page?review=...",
      "plantingProject": "Eden: People+Planet",
      "plantingProjectId": 2,
      "uniqueId": "b9914fbf-9fd0-4f71-97f5-c1794d444d38"
    }
  ]
}
```

Key notes:
- Tree `type` is either `"review"` (a tree for a review) or `"additionalTree"` (added manually).
- The feed is not a complete review list: it holds only the reviews that planted a tree (a forest can pause or cap planting), plus the manually planted trees. For all reviews use `GET /v1/forests/{forestId}/reviews`.
- Review trees have `score`, `text`, `title`, `platformType`, and `url` (link to the original review on the source platform). They may also carry `texts[]`/`ratings[]` for structured reviews — see [Structured review text](#structured-review-text) below.
- On a public page, show trees only as counts or with their date and planting project; reviewer details from this feed belong behind a login.
- Review trees can have `profilePicture`, the reviewer's photo URL (Google, Google Play and Facebook reviews); for its hosts see the Content Security Policy section of the skill.
- Additional trees have `occasion` instead of review data.
- `pageTreeUrl` — link to the tree on the ReviewForest forest page.
- `url` — direct link to the original review on the source platform (only on review trees).

### Structured review text

Review-type trees carry the review text in one of two forms (`GET /v1/widgets/{uuid}/reviews` returns the same fields for every review a widget shows; see the [interactive documentation](https://reviewforest.org/apidoc/)):

- **Simple** — the `text` field holds the full text as a string (with an optional `title`).
- **Structured** — `texts[]` and/or `ratings[]` arrays (combine both if present) break the review down by topic. Items usually are `{ id, text }` (`text` may contain basic HTML — sanitize it); some Kununu items are plain strings, render those as they are. If neither array has entries, use the plain `text`. Common on Kununu, Glassdoor and G2.

```json
{
  "type": "review",
  "name": "Jane S.",
  "score": 4,
  "title": "Mostly positive",
  "texts": [
    { "id": "pros", "text": "Great team and culture" },
    { "id": "cons", "text": "Could improve communication" }
  ],
  "ratings": [
    { "id": "workLife", "text": "Good balance overall" },
    { "id": "salary", "text": "Competitive" }
  ],
  "platformType": "kununu"
}
```


#### Review topic keys

Display labels for the topic `id` values. For any `id` not listed, humanize the key itself as a fallback (the list can grow):

| Key | English Label |
|-----|--------------|
| `advice` | Advice |
| `atmosphere` | Work atmosphere |
| `career` | Career/further training |
| `communication` | Communication |
| `cons` | Cons |
| `environment` | Environmental/social awareness |
| `equality` | Equal rights |
| `image` | Image |
| `leadership` | Superiors' behavior |
| `negative` | What I find bad about the employer |
| `oldColleagues` | Interaction with older colleagues |
| `positive` | What I find good about the employer |
| `problems` | What problems does this product solve for you? |
| `pros` | Pros |
| `salary` | Salary/benefits |
| `suggestion` | Suggestions for improvement |
| `tasks` | Interesting tasks |
| `teamwork` | Team spirit |
| `whatDoYouDislike` | What do you dislike? |
| `whatDoYouLikeTheBest` | What do you like best? |
| `whatProblemsWereSolved` | What problems were solved? |
| `workConditions` | Work conditions |
| `workLife` | Work-life balance |

---

## Keyless widget routes

Both answer without an API key, because the embed widgets call them from every visitor's browser. Use them for anything shown on a public page.

`GET /v1/widgets?uuids={uuid}` (several UUIDs comma-separated) returns `{ count, data: [widget] }`. Each widget carries its settings, its `forestId` and, under `data`, the forest summary: `score`, `reviewAmountOnPlatform` (the review count the badges show), `reviewAmount` (reviews imported into ReviewForest), `totalTreeAmount`, `slug`, `displaySettings`, and for single forests `platforms[]` (`type`, `name`, `keys`; missing when the forest has none). An unknown or deleted UUID answers `200` with `{ count: 0, data: [] }`, so check that the widget is there. Each call counts as an impression of the widget, so don't poll it.

`GET /v1/widgets/{uuid}/reviews` returns the reviews that widget shows, paged (the reviews are in `data`). It applies the widget's dashboard filters and leaves out reviews whose reviewer asked to be anonymized. Optional query parameters: `page`, `pageSize` (1-100), `sortBy` (`date`, `name`, `score`), `order` (`asc`, `desc`), `showReviewOnlyWithText`, `keywordsInclude`, `keywordsExclude`, `minScore`; a parameter you pass replaces the widget's own setting. Each review carries `id`, `uniqueId`, `name`, `score`, `date`, `text`, `texts`, `title`, `ratings`, `platformType`, `platform`, `profilePicture`, `url`, `language` and `isVerified`, each only when it is set. This route is not counted as an impression.

## Forest Page URL

Each forest has a public page at: `https://reviewforest.org/{slug}`

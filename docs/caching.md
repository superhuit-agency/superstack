# Caching

This document explains how the Next.js app caches what it reads from WordPress, and how that cache is refreshed when an editor changes something.

## Overview

The app uses Next.js 16 [Cache Components](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheComponents) (`cacheComponents: true` in `next/next.config.ts`):

- Every cached read of WordPress runs in a `'use cache'` scope with `cacheLife('max')`. It isn't refreshed on a timer, only by a Change (the in-memory cache handler still drops it after 30 days, see [Known gaps](#known-gaps)).
- Each cached entry carries **cache tags** naming what it depends on.
- When an editor changes something, the [nextjs-revalidate](https://github.com/superhuit-agency/nextjs-revalidate) plugin sends a **Change** to `POST /api/revalidate`. The route turns it into `revalidateTag(tag, 'max')` calls.
- `'max'` means stale-while-revalidate: the entry is marked stale, not deleted. The next visitor gets the stale page while a fresh one is generated, and the visitor after that gets the new content.
- A change that may turn a cached page into a redirect, or a cached 404 into a page, **expires** that page instead (`revalidateTag(tag, { expire: 0 })` or `revalidatePath`): the next visitor waits for a fresh render. See [Redirects are never re-rendered in the background](#redirects-are-never-re-rendered-in-the-background) and [A cached 404 is never re-rendered into a page in the background](#a-cached-404-is-never-re-rendered-into-a-page-in-the-background).
- Public pages are served from a prerendered static shell. WordPress is only asked again for what changed, and only when someone next requests it.
- Preview never reads or writes the cache.

> **`cacheTag` declares what an entry depends on; `revalidateTag` announces what changed.**
>
> An entry carries only the tags of the things it actually renders. The route never needs to know which pages show a post: it announces "post 42 changed", and every entry that declared `node:42` goes stale.

---

## Tags

Tag names are built by one helper module, `next/src/lib/cache-tags.ts`, used both by the reads and by the revalidate route, so the two can't drift apart. Never write a tag name by hand.

| Tag | Carried by | Cleared when |
| --- | --- | --- |
| `node:{databaseId}` | the public node read of that post, and of each of its descendants, whose breadcrumbs show its title and URI; block data rendering one post; Navigation block data, for each link bound to a post (the theme resolves its URL to the post's current one) | a `post` change for that ID |
| `nodes:{contentType}` | the public node read of a single post, page… of that type | a scoped `all` of that type. Editing one post clears only its `node:` tag |
| `type:{contentType}` | listings (Query, Latest Posts), post type archives, next / previous post links, per-type sitemaps | a `post` change of that type |
| `content` | term listings whose terms depend on their posts (Terms Query; Taxonomy List when it shows post counts or hides empty terms); listings with no type filter; the sitemap index and the taxonomy sitemaps; blocks that declare no tags | every `post` change |
| `term:{databaseId}` | reads that display a term: post terms, the public node read, term archives, Navigation block data for each link bound to a term | a `term` change for that ID |
| `taxonomy:{taxonomy}` | term listings, term sitemaps and the sitemap index | a `term` change in that taxonomy; a scoped `all` of a type using that taxonomy |
| `menu:{id}` | Navigation block data (block menu ID) | a `menu` change for that ID |
| `settings` | the public node read (it also returns Site settings: SEO defaults, site title), site title / tagline / logo / date blocks, the locale list, the 404 breadcrumbs, sitemaps, blocks that declare no tags | a `settings` change, or `all` |
| `templates` | the FSE template read | a `templates` change, or `all` |
| `redirects` | every redirect lookup, so every cached 404 and cached redirect | a `redirects` change, or `all` |
| `redirect:{uri}` | the redirect lookup for that URI, including a "no redirect" result. Past Next's 256-character limit, the tag is cut and ends with a digest of the whole tag (`cacheTags.redirect`), so the lookup and the route still agree | a `redirect` change for that URI |
| `uris` | public node reads that found **no** node (cached 404s); on a multilingual site, every public node read, since it links to its translations (hreflang, language switcher); Page-dependent blocks that found no post at the Base URI | a `post` change whose URI changed (publish, unpublish, trash, delete, slug change), a `term` change whose URI changed (creation, delete, slug or parent change), or `all` |
| `nodes` | every cached read | `all` only: **Purge all**, or a change to an [option that moves URIs](#options-that-move-uris) |

Term tags use the term's database ID, not its slug, so a slug rename needs no old slug. Queries that render terms must fetch `databaseId`.

### Cached reads

| Read | File | Tags |
| --- | --- | --- |
| Public node read | `next/src/lib/get-node-by-uri.ts` (`getPublicNodeByURI`) | `node:{id}`, `nodes:{type}`, `settings`, the `term:` tags of its categories and tags, the `node:` tags of a page's ancestors; a post type archive gets `type:{type}`; `uris` on a multilingual site or when no node is found. A `/page/{n}` the node doesn't have (no loop inheriting the template query, or past its last page) is a cached 404 carrying the node's tags and its loops', so a new post can bring it back |
| Redirect lookup | `next/src/lib/get-redirection.ts` | `redirect:{uri}`, `redirects` |
| Locale list | `next/src/i18n/get-locales.ts` | `settings` |
| 404 breadcrumbs | `next/src/lib/get-not-found-breadcrumbs.ts` | `settings` |
| FSE templates | `next/src/lib/get-fse-templates.ts` | `templates` (see [FSE Templating](./fse-templating.md#refreshing-templates)) |
| Sitemap | `next/src/lib/get-sitemap-data.ts` | index: `content` + `settings` + `taxonomy:{taxonomy}` of each taxonomy; per type: `type:{type}` + `settings`; per taxonomy (term archives): `taxonomy:{taxonomy}` + `content` + `settings` |
| Block data | `next/src/lib/get-cached-block-data.ts` | the block's own `cacheTags` |

All of them also carry `nodes`. The build-time URI list (`get-all-uris.ts`, used by `generateStaticParams`) is not cached: it only runs during the build.

The public node read takes plain arguments only (URI, language, route page), since they make up the cache key. Preview uses a separate, uncached read (`getPreviewNodeByURI`) that carries the user's auth token. Never pass a token or a preview flag to a cached function.

---

## Block data

A block's `data.ts` is bundled into both the Next server and the WordPress block editor, so it never imports `next/cache`. Outside preview, its `getData` runs inside `getCachedBlockData` (`next/src/lib/get-cached-block-data.ts`), a Next-only wrapper with one cache entry per block name, attributes and language.

A block declares two things in its `data.ts`:

- **`cacheTags`**, returned next to the data and built with `cache-tags.ts`, e.g. `{ title, cacheTags: [cacheTags.settings()] }`. A block returning none falls back to `content` and `settings`, so it's fetched again after every post or settings change. A block returning `cacheTags: []` is only refreshed by Purge all.
- **`export const usesBaseUri = true;`**, for a Page-dependent block, one that reads the Base URI through `baseUriContext()`. It adds the Base URI to the block's cache key. It can also be a function of the block's attributes, for a block that reads the Base URI with some of them only. Every other block gets one entry per site, not per page, which keeps WordPress load and cache memory down. Forgetting it is an ESLint error, and fails `next build` with a `BaseUriNotDeclaredError`.

A `getData` returns empty data when there's nothing to show, and throws only for a failure. Outside preview, any error thrown while preparing a block's data, in the content or the template, fails the page render, so a broken block is never cached: the page keeps serving its previous version, or answers a 500 if it was never cached: Next's plain-text `Internal Server Error` on a full page load, the error page (`next/src/app/error.tsx`) on a client-side navigation. In preview, the block renders with its own attributes instead. See [ADR 1](./adr/0001-block-errors-fail-the-public-render.md).

Which tags to return for which data, and why the opt-in exists, is detailed in [FSE Templating › Caching block data](./fse-templating.md#caching-block-data).

---

## The revalidate route

`next/src/app/api/revalidate/route.ts` speaks version 2 of the nextjs-revalidate contract:

```http
POST /api/revalidate/
Authorization: Bearer <REVALIDATE_SECRET>
Content-Type: application/json

{ "version": 2, "changes": [ { "subject": "post", "id": 42, "type": "post", "before": { "uri": "/hello/" }, "after": { "uri": "/hello-world/" } } ] }
```

The secret comes from `REVALIDATE_SECRET` (see `next/.env.example`) and must match the one set in the plugin. It travels in a header, never in the URL, so it doesn't leak through access logs, browser history or referrers.

**A front-end behind basic auth** (e.g. a staging site) has its credentials in the plugin's revalidate domain: `https://user:pass@staging.example.com`. From nextjs-revalidate 2.1, the plugin then sends them as `Authorization: Basic …`, and the secret in a header of its own:

```http
Authorization: Basic <base64(user:pass)>
X-Nextjs-Revalidate-Secret: <REVALIDATE_SECRET>
```

The route reads `X-Nextjs-Revalidate-Secret` when the request has it, and `Authorization: Bearer` otherwise, both compared in constant time. The starter ships nextjs-revalidate 2.1.1 (`wordpress/composer.json`), so a front-end behind basic auth works out of the box. Plugin 2.0 can't reach one: its `Bearer` replaces the credentials.

How each change is mapped:

| Change | Clears |
| --- | --- |
| `post` | `node:{id}`, `type:{type}`, `content`; plus `uris` when `before.uri !== after.uri` (a missing side counts as no URI), and then `revalidatePath(before.uri)` and `revalidatePath(after.uri)` for each side that has one, decoded. The post's `terms` on each side (2.1) are ignored: the term archives and listings that show the post carry `type:{type}`, and clearing their `term:` tags would also refresh every other post in those terms |
| `term` (2.1) | `term:{id}`, `taxonomy:{taxonomy}`; plus `uris` when `before.uri !== after.uri` (a creation, a delete, a slug or parent change), and then `revalidatePath(before.uri)` and `revalidatePath(after.uri)` for each side that has one, decoded |
| `redirect` | `redirect:{uri}`, expired, the URI normalised by `normalizeUri` as in the lookup: path only, decoded, lowercased, with leading and trailing slashes; and `revalidatePath(uri)`, decoded |
| `redirects` (2.2) | `redirects`, expired: every cached 404 and cached redirect. Sent when a [regex rule](#regex-redirections) changes, with no other field |
| `path` | `revalidatePath(uri)`, decoded: the path as the visitor sees it, not a rewritten route |
| `menu` | `menu:{id}` (`locations` is ignored: nothing reads classic menus by location) |
| `templates` | `templates` |
| `settings` | `settings` |
| `all` | `nodes`, `settings`, `templates`, `uris`: everything; and `redirects`, expired |
| `all` with `type` | `nodes:{type}`, `type:{type}`, and `taxonomy:{t}` for each of `taxonomies` |

Every path given to `revalidatePath` is decoded first by `decodePath()` (`next/src/lib/cache-tags.ts`), keeping its case: Next tags a page by its decoded path, while WordPress sends a non-ASCII slug percent-encoded in lower case (`/caf%c3%a9/`), which would never match.

Renaming a parent page sends a `post` change for the parent only. Its descendants' node reads carry `node:{parent}` for their breadcrumbs, so they go stale too: one entry per descendant (and per paginated route), however small the edit. When the parent's slug or its own parent changes, the plugin also reports each descendant whose URI moved as a `post` change of its own, so its old URI stops serving.

A term works the same way. Renaming a category sends one `term` change, however many posts it holds: every page that displays it (its archive, the posts in it, term lists, menu links to it) carries `term:{id}`, and every term listing of its taxonomy `taxonomy:{taxonomy}`. When a category's slug or parent changes, the plugin also reports each descendant whose URI moved, and deleting a term reports the default term (*Uncategorized*) the delete moved posts into ([ADR 0040](https://github.com/superhuit-agency/nextjs-revalidate/blob/v2.1.1/docs/adr/0040-a-term-reports-itself-and-a-post-the-terms-it-is-in.md)). Tags are cleared by ID, not slug, so a slug change needs no old slug.

Responses:

| Request | Response |
| --- | --- |
| Missing or wrong secret | `401` |
| Body isn't JSON, `version` isn't `2`, or `changes` is missing | `400`, so the plugin reports a failure in wp-admin |
| Anything else | `200` as soon as the tags are marked stale or expired |

Unknown subjects and unknown fields are ignored, so a minor plugin release never breaks the site. The contract is covered by `route.test.ts` (`npm --prefix ./next test`). If you change the route, change the tests with it.

### Redirects are never re-rendered in the background

The catch-all page looks a redirect up only for a URI that has no node, and calls `permanentRedirect()` or `redirect()` when it finds one. When a stale entry is re-rendered in the background and that render ends in a redirect, Next 16 caches the response as a 308 (or 307) **without its `Location` header**, and serves it as a HIT until the next invalidation. Clients without JavaScript (crawlers, `curl`, link checkers) can't follow it. A blocking render caches the redirect correctly.

This is a Next.js bug, reproduced from 16.2.3 to 16.5.0-canary.3 ([repro](https://github.com/kuuak/next-swr-redirect-location-repro)). Its root cause is [vercel/next.js#98600](https://github.com/vercel/next.js/issues/98600), and [vercel/next.js#99220](https://github.com/vercel/next.js/pull/99220) fixes it. Once a Next release includes that fix, the expiries below can go back to stale-while-revalidate.

A URI with no node is looked up only on its first page: a `/page/{n}` with no node answers 404 without a redirect lookup, since the lookup would be for the URI without its page. So `/old/page/2/` doesn't follow the redirect of `/old/`.

So every change that can turn a cached page into a redirect expires that page rather than marking it stale:

- a `redirect` change: `redirect:{uri}`, which a cached 404 at that URI carries, and the page at the path (`revalidatePath`), which may be a page rather than a 404, e.g. a post's old URI once Redirection's slug monitor redirects it;
- a `post` change whose URI changed: the page at its old URI (`revalidatePath(before.uri)`), which an existing redirect from that URI now applies to. Its descendants' old URIs too: the plugin sends a change for each of them;
- a `term` change whose URI changed: the page at the term archive's old URI, the same way;
- a `redirects` change and `all`: `redirects`, which every cached 404 and cached redirect carries (only a URI with no node looks a redirect up), so a URI that is now a redirect source, or a redirect to another target, renders it. This is what covers [regex redirections](#regex-redirections).

Only tags that no change marks stale are expired: a later `revalidateTag(tag, 'max')` on an expired tag replaces its expiry, and the page would be re-rendered in the background after all ([vercel/next.js#99862](https://github.com/vercel/next.js/issues/99862)). That's why the post's `node:{id}`, the term's `term:{id}` and `uris` stay stale-while-revalidate, and the old URI is expired by path instead (the new one too, see [below](#a-cached-404-is-never-re-rendered-into-a-page-in-the-background)).

The next request for each of these pages waits for WordPress (`x-nextjs-cache: MISS`). They are rare changes, and only those pages pay for it: one page per redirect, two per moved post or moved term (its old and new URI), and every cached 404 and cached redirect on a regex rule change or Purge all.

### A cached 404 is never re-rendered into a page in the background

When a stale entry is re-rendered in the background, Next renders it with the response object of the request the stale entry was just served to. For a cached 404, that response's status is already 404, and Next decides from it that the render is a not-found render: it resolves the metadata of the not-found boundary instead of the page's `generateMetadata`, and adds `<meta name="robots" content="noindex">`. The page itself renders its new content, so the entry is cached as a `200` with the post's body and the 404's `<head>`: no `<title>`, no `og:title`, no description, canonical or hreflang, and `noindex`, until its next invalidation. A crawler user agent (`Googlebot`) still got the right head in testing: Next doesn't serve it that cached HTML.

This is a Next.js bug, still in 16.5.0-canary.19 (`is404: res.statusCode === 404` in `app-render.tsx`), reported as [vercel/next.js#71440](https://github.com/vercel/next.js/issues/71440) for the `noindex` side. A blocking render gets a fresh response, so it isn't affected.

So a `post` or `term` change whose URI changed also expires the page at its new URI (`revalidatePath(after.uri)`), which may be a cached 404: a post published there, or a post or a term moved there. Its descendants' new URIs too, through their own changes. `uris` stays stale-while-revalidate, as above.

Not covered, since the route doesn't know their paths: a `/page/{n}` cached as a 404 that later gets content. That's a `/page/{n}` of the new URI, cached before it had content, e.g. `/blog/category/clips/page/2/` before a category moves to `/blog/category/clips/`; and a page past an archive's last one, e.g. `/blog/page/3/`, which a new post brings back: it carries the archive's `type:{type}` (see [Cached reads](#cached-reads)), which the publish marks stale. Either is re-rendered in the background with the 404's head. Expire it with the plugin's **Probe** tab, which sends a `path` change for it.

---

## Known gaps

### Breadcrumbs

A post's breadcrumbs can show what its node read isn't tagged with: the parent categories of its category, and on a site with a static front page, the posts page. Renaming either leaves the trail as it was until the post itself changes. A parent category's slug or parent change is covered: the plugin reports each child category whose URI moved, and the posts in it carry the child's `term:{id}`. A page's ancestors are covered too (see [The revalidate route](#the-revalidate-route)).

**Workaround:** after renaming a parent category or the posts page, use **Purge all** in the plugin's wp-admin screen (**Settings › Next.js Revalidate**). It sends an `all` change, which marks every cached entry stale. Pages then refresh one by one as they're requested, each asking WordPress again, so avoid it on a busy site at peak time.

### Synced patterns

WPGraphQL Gutenberg inlines a synced pattern's (`wp_block`) content into the `blocksJSON` of whatever uses it, so it's cached inside each post's node read, and inside the templates read when a template or a template part uses it. A pattern isn't viewable, so the plugin reports nothing for it. The theme does instead (`wordpress/theme/includes/admin/nextjs-revalidate.php`): when a pattern is saved, trashed, restored or permanently deleted, it finds the published and private posts whose content uses it, directly or through patterns that nest it, and reports:

- a `post` change for each post using it, through `nextjs_revalidate_post()`;
- a `templates` change when a template or a template part uses it. The plugin has no public function for that change, so the theme adds it to the request's pending changes the way the plugin's own `FseSnapshot` does. Check this still works after updating the plugin.

All of them go to the front-end in the request the save made, like any other change. To find the users, a `LIKE` on `post_content` narrows the candidates, which scans the posts table, then each candidate's blocks are parsed to keep exact `core/block` references. That's fine for an edit as rare as a pattern save, with one more query per level of nesting.

Not covered: a template or a template part that uses a pattern from a theme file (`templates/*.html`, `parts/*.html`) rather than from the database, since a pattern is referenced by its database ID. Use **Purge all** after editing such a pattern.

### Users and media

The plugin never reports a user. Author names, bios and avatars, shown by PostAuthor, PostAuthorName, LatestPosts and Query, stay as they are after a profile edit until **Purge all** or the [30-day expiry](#entries-expire-after-30-days-in-memory).

Nor does it report a media edit: it ignores attachments, which have no page of their own. What a block reads from the attachment itself rather than from the post's content, such as a featured image's alt text or sizes, stays the same way. An image block's alt text is saved in the post's content, so it changes with the post.

**Workaround:** re-save the posts concerned, or use **Purge all**.

### Options that move URIs

From nextjs-revalidate 2.1.1, a change to a **routing setting**, an option that decides which content lives at which path, sends an `all` change, the same as **Purge all** ([ADR 0044](https://github.com/superhuit-agency/nextjs-revalidate/blob/v2.1.1/docs/adr/0044-a-routing-setting-reports-a-revalidate-all.md)):

- the permalink structure and the category and tag bases (**Settings › Permalinks**), which move the URI of every post or term at once;
- the front page and the posts page (`show_on_front`, `page_on_front`, `page_for_posts`) and **Blog pages show at most** (`posts_per_page`) in **Settings › Reading**;
- Polylang's default language and URL options (`default_lang`, `hide_default`, `force_lang`, `rewrite`, `domains`, `redirect_lang`), which decide whether and how the language is in the URL. A change of default language used to send a `settings` change only.

A save sends one `all`, however many of these it changes, and none when it changes none of them. `all` clears everything (see [The revalidate route](#the-revalidate-route)), so pages at URIs that moved, cached 404s at URIs that now have content, and listings and menu links that show a moved URI all follow. It costs as much as **Purge all**: every cached entry is marked stale, so each page is served once more as it was, then rendered again on its next request; and every cached 404 and cached redirect is expired, so its next request waits for WordPress (see [Redirects are never re-rendered in the background](#redirects-are-never-re-rendered-in-the-background)). Avoid changing these options on a busy site at peak time.

An old URI that a Redirection rule now covers doesn't follow, e.g. a rule from the old permalink structure to the new one. Its page carries `nodes`, which `all` marks stale rather than expires, so the background render ends in the redirect, and the 308 is cached without its `Location` (see [Redirects are never re-rendered in the background](#redirects-are-never-re-rendered-in-the-background)). **Purge all** leaves it the same way. Expire such a URI with the plugin's **Probe** tab, which sends a `path` change for it.

Not covered: another plugin's routing options, such as a custom post type's rewrite slug. Use **Purge all** after changing one.

Nothing in the front-end reads `posts_per_page`, so the `all` it sends doesn't change any listing: a Query Loop paginates by the `perPage` saved in the block. A loop that inherits the template's query has no **Items per page** of its own: the block editor sets its `perPage` to `posts_per_page`, so a new value reaches it once the template or page holding it is opened in the editor and saved again. Until then, the theme's `archive.html` lists 10 posts per page.

Before 2.1.1, the theme added the three Reading options to the plugin's site settings as a stopgap, so saving them sent a `settings` change ([ADR 0037's amendment](https://github.com/superhuit-agency/nextjs-revalidate/blob/v2.1.1/docs/adr/0037-a-settings-change-reports-what-every-page-renders.md#amended-for-superstack141-a-front-end-may-opt-its-reading-options-in)). That change left cached 404s and listings stale, and the `all` covers it, so the theme no longer adds them.

### A post made private

A post going from published to private keeps its URI: the plugin sends the same URI on both sides, so the route expires no path and only marks `node:{id}` stale. The background render then answers 404, which is right. If a Redirection rule exists at that URI, it ends in the redirect instead, and the 308 is cached without its `Location` (see [Redirects are never re-rendered in the background](#redirects-are-never-re-rendered-in-the-background)). This is rare.

**Workaround:** expire that URI with the plugin's **Probe** tab (**Settings › Next.js Revalidate**), which sends a `path` change for it.

### Regex redirections

See [Regex redirections](#regex-redirections): use **Purge all** after changing a regex rule with nextjs-revalidate older than 2.2, or after editing a regex rule into a literal one.

### Entries expire after 30 days in memory

`cacheLife('max')` revalidates after 30 days. The default in-memory cache handler doesn't serve a stale entry past that window: it treats an entry written more than 30 days ago as missing (`next/dist/server/lib/cache-handlers/default.js`). The content isn't wrong, but the next request for it is a **MISS** that waits for WordPress, as after an eviction. On a site nobody edits for a month, each page pays one such render.

---

## Regex redirections

A Redirection rule whose source is a regular expression (e.g. `^/old-blog/(.*)` → `/blog/$1`) names no single path, so no `redirect:{uri}` tag can cover it. The redirect lookup caches its answer per URI, "no redirect" included: until those answers are cleared, every URI the rule covers that was already looked up keeps answering 404, and editing or deleting the rule leaves the URIs it redirected redirecting.

From nextjs-revalidate 2.2, adding, editing, enabling, disabling or deleting a regex rule sends a `redirects` change ([nextjs-revalidate#207](https://github.com/superhuit-agency/nextjs-revalidate/issues/207)). The route expires the `redirects` tag, so each cached 404 and cached redirect renders its new answer on its next request (see [Redirects are never re-rendered in the background](#redirects-are-never-re-rendered-in-the-background)). Pages that show content stay cached. A rule that is changed while disabled sends nothing.

**Use Purge all instead** in two cases. It expires the same cached 404s and cached redirects:

- with nextjs-revalidate 2.0 or 2.1, which send nothing for a regex rule, after any change to one. The starter ships 2.1.1 (`wordpress/composer.json`);
- with any version, after editing a regex rule into a literal one. On Redirection 5.9.0 and later the plugin only sees the rule as it is now, so it reports the new path and not the URIs the old expression covered.

---

## Sizing the cache

The default in-memory cache handler is used. It's an LRU cache limited by `cacheMaxMemorySize` (50 MB by default). An entry that falls out of it isn't stale, it's gone: the next request is a **MISS** that waits for WordPress.

To see whether the limit is too low, start a production build with the debug log (see [Verifying caching end to end](#verifying-caching-end-to-end)). `NEXT_PRIVATE_DEBUG_CACHE=1` logs every cache read and write. Browse the site's most visited pages, then browse them again: pages that should still be cached but log a miss or a new write were evicted. Raise the limit in `next/next.config.ts`:

```ts
const nextConfig: NextConfig = {
	cacheComponents: true,
	cacheMaxMemorySize: 200 * 1024 * 1024, // bytes
	// …
};
```

The memory is taken from the Node process: leave room for it on the server.

Never measure with `next dev`: it adds a hash to cache keys, so entries aren't reused the way they are in production.

---

## Known risks

- **PM2 cluster mode silently breaks tag revalidation.** The cache lives in each process, and a revalidation reaches only the process that received it. The shipped `next/ecosystem.config.js.example` runs a single process. Adding `instances: 'max'` or `exec_mode: 'cluster'` would make invalidation intermittent, with no error. Running several instances needs a shared cache handler (e.g. Redis), which this starter doesn't include.
- **Bursts of WordPress reads.** A change can mark every page stale, and each re-render sends all its block reads at once. `fetchAPI` keeps at most `WORDPRESS_FETCH_CONCURRENCY` (6) requests in flight per process, and retries a refused or dropped read (408, 425, 429, 5xx, network errors, a 15 s timeout) with a jittered backoff, honouring `Retry-After`. It stops after 45 s, waiting for a slot included, before Next's 50 s limit to fill a cache entry during a prerender, so a read fails with its own cause rather than a cache timeout. `WORDPRESS_FETCH_TIMEOUT` can't extend that budget: an attempt is cut at the time left. A cache entry that makes several reads in a row can still reach that limit when WordPress is that slow. Mutations get one attempt. See `next/.env.example`.
  - **Sizing the cap for builds.** `next build` prerenders up to 8 pages at once per worker (`experimental.staticGenerationMaxConcurrency`), and all their reads queue behind that worker's cap. A batch takes about 8 pages × uncached reads per page × WordPress's answer time ÷ the cap: 8 × 30 × 0.3 s ÷ 6 = 12 s, and 32 s at 0.8 s a read (48 s with a cap of 4). A read still waiting for a slot after 45 s fails with `No free slot before the 45000 ms budget ran out`. Then raise `WORDPRESS_FETCH_CONCURRENCY` if WordPress has the PHP workers for it (each build worker gets its own cap), or lower `staticGenerationMaxConcurrency`.
- **No persistence.** The cache is in memory: a restart or a deploy starts it empty, and the first visitors after it wait for WordPress. On serverless, entries may not survive between requests.
- **Preview is slower.** Draft Mode re-runs every cached function and writes nothing, so every block's data is fetched from WordPress on every preview load. That's correct, but editors will notice.
- **`<Activity>` ships with Cache Components.** Component state (dropdowns, dialogs, form inputs) now survives client-side navigation. This will likely be reported as a component bug: reset state on navigation where it matters, in a `useLayoutEffect` on `usePathname()`, which re-runs when `<Activity>` shows the page again (see `NavigationSubmenu`). A page left also stays in the document, hidden: build element IDs with `useId()`, never fixed or from a label, or they appear twice.
- **Floods of random URLs.** Each URL that finds no post is cached as a small 404, and the LRU doesn't count key overhead against its limit. A flood of random URLs (e.g. a bot scan) creates many small entries that use more memory than the 50 MB limit implies. It's still much better than each one reaching WordPress.
- **Sizing.** Hot entries evicted by a too-small `cacheMaxMemorySize` show up as misses, not errors. See [Sizing the cache](#sizing-the-cache).
- **The 404 page is an empty shell until JavaScript renders it.** When the catch-all page calls `notFound()`, Next 16.3.0 to at least 16.5.0-canary.3 with Cache Components answer with an empty `<html id="__next_error__">` shell, without `lang`, and the 404 template only appears once JavaScript renders it ([#234](https://github.com/superhuit-agency/superstack/issues/234), [vercel/next.js#99287](https://github.com/vercel/next.js/issues/99287)). Only 16.2.5 to 16.2.12 server-rendered the template, and only in a prerender, but they're affected by critical advisories patched in 16.4.1 ([GHSA-673q-mjm6-r5xr](https://github.com/vercel/next.js/security/advisories/GHSA-673q-mjm6-r5xr) in `use cache` functions, [GHSA-2464-fhr4-w9xw](https://github.com/vercel/next.js/security/advisories/GHSA-2464-fhr4-w9xw) in the image optimizer), so this starter ships 16.4.3 with the shell ([#279](https://github.com/superhuit-agency/superstack/issues/279)). When a Next release fixes it ([vercel/next.js#100648](https://github.com/vercel/next.js/pull/100648)), upgrade and check that a 404 URL's HTML has `<html lang>` and the 404 template again.

---

## Verifying caching end to end

Automated tests cover the route's contract only. Check the rest by hand against a real WordPress running nextjs-revalidate 2.0 or later, after any change to the reads, the tags or the route.

Always use a production build, never `next dev`:

```bash
cd next
npm run build
NEXT_PRIVATE_DEBUG_CACHE=1 npm run start
```

After a change, a page should go **HIT → STALE → HIT**, with the new content on the last HIT. A **MISS** in between means something expired or was evicted instead of going stale.

Read it from the `x-nextjs-cache` response header (e.g. `curl -sI http://localhost:3000/hello/ | grep -i x-nextjs-cache`). Next doesn't set that header on a response that streams dynamic holes into the static shell, so when it's missing, follow the entries in the `NEXT_PRIVATE_DEBUG_CACHE` log instead.

To see which reads actually reach WordPress, add `DEBUG_PERFS=1`. `fetchAPI` then prints a table of its WordPress requests (count, total, average and max duration per query) once a burst of requests settles:

```bash
DEBUG_PERFS=1 NEXT_PRIVATE_DEBUG_CACHE=1 npm run start
```

Since `fetchAPI` only runs on a cache miss, reloading a cached page should print nothing, and after a change only the reads carrying the changed tag should show up. The table is per process, and a build worker may exit before printing its own, so read it on `npm run start` rather than during `npm run build`.

Check the sequence for each of these:

- [ ] Editing a post
- [ ] Publishing a new post: it appears in listings
- [ ] Changing a slug: the old URI stops serving, the new one works
- [ ] Renaming a parent page: its child pages' breadcrumbs follow. Changing its slug: the children's old URIs stop serving
- [ ] Publishing at a URI that used to 404 (request it twice first, so the 404 is a **HIT**): **MISS → HIT**, and the response has the post's `<title>` and `og:title`, without `<meta name="robots" content="noindex">`. Check the whole HTML with `curl`, with a browser user agent and with a crawler's (e.g. `-A Googlebot`), see [A cached 404 is never re-rendered into a page in the background](#a-cached-404-is-never-re-rendered-into-a-page-in-the-background). A URI that still has no post stays a 404
- [ ] On a multilingual site, changing a translation's slug or publishing a new one: the other languages' hreflang and language switcher follow
- [ ] Editing a template part in the Site Editor
- [ ] Editing a block menu in the Site Editor
- [ ] Moving a page a block menu links to (new slug or parent): the menu links to its new URI
- [ ] Renaming a category: the posts that display it, its archive and the term listings of its taxonomy follow. Changing its slug: its old archive URI stops serving, the new one works. Changing it to a URI that was a cached 404: **MISS → HIT**, with the category's `<title>` and `og:title`
- [ ] Adding a redirect, from a cached 404 and from a slug change: the source goes **HIT → MISS → HIT**, a 308 with a `Location` header on both
- [ ] Purge all

And:

- [ ] Editing one post doesn't refresh an unrelated post's page.
- [ ] A `path` change evicts that path's cached entries.
- [ ] Preview shows the latest draft and bypasses the cache: the `NEXT_PRIVATE_DEBUG_CACHE` log shows no cache read or write for the request, and `Cache-Control` starts with `private, no-cache, no-store`. Draft Mode responses can still carry `x-nextjs-cache: HIT`: don't judge by that header.
- [ ] A URL with no post answers 404 and shows the 404 template (header, breadcrumbs, footer). On Next 16.4.3 the HTML itself is an empty shell (see [Known risks](#known-risks)): once Next fixes it, check with `curl` that the HTML has `<html lang>` and the template, not only the `<script>` payload.
- [ ] The WordPress editor bundle builds (`npm --prefix ./wordpress run build`) and blocks show live data in the editor.
- [ ] `npm run build` still reports the catch-all page (`/[[...uri]]`) as a static shell (Partial Prerendering).

---

## Upgrading an existing project

A project started before Cache Components (route-level `revalidate = 3600`, nextjs-revalidate 1.x) needs all of this in one deploy:

1. **Deploy nextjs-revalidate 2.0 or later together with this route.** Plugin 2.0 speaks contract version 2 (a `POST` with the secret in a header), which the old route doesn't understand, and this route rejects a 1.x request. In `wordpress/composer.json`, require `superhuit-agency/nextjs-revalidate` `^2.1` and point the `package` repository that defines it to the 2.1.1 release (its `version` and `dist.url`), as this starter does: 2.0 can't reach a front-end behind basic auth (see [The revalidate route](#the-revalidate-route)), and before 2.1.1 the options that move URIs send no change (see [Options that move URIs](#options-that-move-uris)).
2. **Configure the plugin** in **Settings › Next.js Revalidate**: the revalidate domain is the front-end's URL (`NEXT_URL`), the secret is the front-end's `REVALIDATE_SECRET`, and the path is `/api/revalidate/`. With its trailing slash, the request skips the 308 that `trailingSlash: true` answers `/api/revalidate` with. The plugin splits a 1.x revalidate URL into a domain and a path on its first admin request after the upgrade: add the trailing slash to that path. See [Deployment](./setup/deployment.md#-configure-nextjs-revalidate).
3. **Set `WORDPRESS_PREVIEW_SECRET` on the front-end** of every environment ([#239](https://github.com/superhuit-agency/superstack/pull/239)). The preview route no longer falls back to `spck`: without the variable, every preview answers `401`. Deploys don't add it: `next-deploy` copies `next/.env.example` to an SSH environment's `shared/.env` only when that file is missing (`rsync --ignore-existing`), and a Vercel project needs it in its environment variables. Set the same value in WordPress, which sends it through the theme's `get_preview_secret()`: an environment variable or a `wp-config.php` constant of that name, `spck` when neither is set (see step 10). See [Deployment › Configure preview](./setup/deployment.md#-configure-preview).
4. **Pin `next` and `eslint-config-next` to exactly `16.4.3`**, without a `^` ([#245](https://github.com/superhuit-agency/superstack/pull/245), [#279](https://github.com/superhuit-agency/superstack/issues/279)). 16.4.0 and earlier, 16.2.12 included, are affected by critical remote code execution advisories. Since 16.3.0, a 404 answers with an empty shell until JavaScript renders the template (see "The 404 page is an empty shell" in [Known risks](#known-risks)).
5. **Remove every `export const revalidate`, `dynamic` and `fetchCache`.** Next 16 fails the build on route segment config with `cacheComponents` on. On a multilingual site that includes `src/app/[lang]/layout.tsx`, generated by the lang migration: also port [#226](https://github.com/superhuit-agency/superstack/pull/226) into it (`notFound()` for a first segment `getLocales()` doesn't list, then `langContext(lang)`), and into `src/app/[lang]/not-found.tsx`, which reads the language back with `langContext()` and passes it to the template and breadcrumbs reads. Compare with `generators/templates/lang-migration/lang-layout.tsx` and `next/src/app/not-found.tsx`.
6. **Update each custom block's `data.ts`** (see [Block data](#block-data)):
   - return the `cacheTags` its data depends on;
   - declare `export const usesBaseUri = true;` if it reads `baseUriContext()`, or a function of its attributes when only some of them make it read it, like `core/terms-query`'s `termQuery.inherit` ([#243](https://github.com/superhuit-agency/superstack/pull/243)); and `usesArchiveContext`, a boolean or such a function too, if its data changes with the archive being viewed;
   - stop catching `fetchAPI` errors into `{}` or an empty result: `fetchAPI` throws a `WordPressReadError` on a failed read, which must propagate so the failure isn't cached.
7. **Check each template's `getData`** (`next/src/components/templates/*/data.ts`). It runs inside the public node read, so what it returns is cached with that read's tags only: data about other posts, such as the related posts `SinglePost` used to fetch, stays as it was when they change. Move it into a block that returns its `cacheTags`.
8. **Replace `getNodeByURI`** (now internal to `next/src/lib/get-node-by-uri.ts`) with `getPublicNodeByURI(uri, lang, routePage)`, or `getPreviewNodeByURI(uri, lang, routePage, auth, previewDraft)` in preview. Never pass a token to the public one.
9. **Drop the FSE snapshot.** Remove the `predev` and `prebuild` scripts from `next/package.json`, and delete `next/src/lib/fse/` and `next/scripts/fetch-fse-templates-and-parts.ts`: templates are a cached read now (see [FSE Templating](./fse-templating.md#template-read)).
10. **Port the theme files** under `wordpress/theme/includes/`, and load the new ones in `_loader.php`:
    - `admin/nextjs-revalidate.php`. Its `skip_theme_post_types` filter stops a block menu, template or template part save from also being reported as a `post` change, which clears `content` (every listing) and, when its URI changes, `uris`. A project that already ported its `add_reading_settings` filter, which added the Settings › Reading options to the plugin's site settings, can drop it with plugin 2.1.1 (see [Options that move URIs](#options-that-move-uris)). Kept, it only sends a `settings` change beside the `all`. A project exposing another internal post type to WPGraphQL adds it to `skip_theme_post_types`.
    - `graphql/navigation-inner-blocks.php`. Without its bound-URL resolution, a menu link keeps the URL stored when it was added, so it keeps pointing at a moved page's old URI.
    - `helpers/get-preview-secret.php`, `admin/template-redirect-preview.php` and `public/next-redirect.php`. Without them, WordPress keeps sending the hard-coded `spck`, which a front-end with a secret of its own refuses (step 3).
11. **Port the test and lint setup with `.github/`** ([#227](https://github.com/superhuit-agency/superstack/pull/227), [#242](https://github.com/superhuit-agency/superstack/pull/242)). The deploy workflows run `npm --prefix next test` before shipping Next.js, and pull requests run `checks.yml` (Vitest, `tsc --noEmit`, ESLint). Without the `test` script, `vitest`, `happy-dom` and `next/vitest.config.ts`, every deploy fails. Port `next/eslint-rules/` and the `superstack` block of `next/eslint.config.mjs`, which enforce `usesBaseUri` (step 6). Then generate the project's own baseline with `npx eslint . --suppress-all` in `next/` rather than copying the starter's `eslint-suppressions.json`: delete a copied one first, since `--suppress-all` adds to the file and keeps its entries. See [Deployment › Pull request checks](./setup/deployment.md#-pull-request-checks).
12. **Optionally**, tune WordPress reads with `WORDPRESS_FETCH_MAX_RETRIES`, `WORDPRESS_FETCH_RETRY_DELAY`, `WORDPRESS_FETCH_TIMEOUT` and `WORDPRESS_FETCH_CONCURRENCY`, and log them with `DEBUG_PERFS=1` (see `next/.env.example`).
13. **Keep PM2 to one instance** (see [Known risks](#known-risks)).

Then run the checks in [Verifying caching end to end](#verifying-caching-end-to-end).

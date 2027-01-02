# API changelog

Changes to Tela's API for apps, newest first. See [policy.md](policy.md) for how changes are made
and announced.

## 2027-01-02

- **A feed's or a post's number works only for what Tela has shown the member.** A blog another member
  added for themselves cannot be reached by its number: a `subscribe` to it is `rejected` with
  `invalid`, and a like, recommendation or highlight of its posts changes nothing. Whatever a sync, a
  public page or a search gave your app is not affected.
- **`feedId` from `POST /v1/feeds/discover` is null for such a feed**, as for one new to Tela. Add it
  by its address with `POST /v1/feeds`, as before; it takes nothing from the day's count. The format
  did not change; both narrowed without notice, as a security fix (see [policy.md](policy.md)).

## 2026-12-14

- **A body's `html` may hold MathML.** A formula a blog writes as TeX (in dollars, `\(…\)`,
  `\[…\]`, an `equation` environment, MathJax's scripts, KaTeX's output or a TeX image service's
  picture) is now an inline `<math>` element in `blocks[].html` from `/v1/bodies` and content
  objects, with `display="block"` when displayed and its TeX in `alttext`. Browsers and most web
  views draw MathML as it is; an app that does not can draw `alttext` itself. Posts with math get
  a new version, so a new `contentKey`. The format did not change.

## 2026-12-09

- **A feed's `feedUrl` leaves out a credential the member did not add.** When a feed's stored
  address carries a user, a password or a parameter named like a key or token, and the member is
  not the one who added the feed, `feedUrl` is that address without them, in `/v1/sync`'s `feeds`,
  `POST /v1/feeds` and `/v1/articles/{id}`; rows synced before are sent again. Feeds are shared,
  and these carried the key another member typed. The format did not change; the meaning of
  `feedUrl` narrowed for those feeds without notice, as a security fix (see
  [policy.md](policy.md)).

## 2026-12-08

- **A blog's `feeds` leave out any feed whose address carries a credential**: a user or password,
  or a query parameter named like a key or token (RSSHub's `key` and `code`, `token`, `auth`,
  `api_key` and the like). `GET /v1/sites/{id}` lists the blog's other feeds, and
  `POST /v1/feeds/discover` no longer offers such a feed from the feeds Tela keeps, unless it is
  the address you sent or the one it redirected to. The format did not change.

## 2026-11-25

- **`removed.articles` also lists posts Tela removed**, which it does, rarely, for one its blog took
  down. Nothing arrives in its place: drop the post, and what the member did with it. The format did
  not change.
- **A post's title can change without its body.** When a blog edits only a title, the `articles` row
  comes again with the new one and the same content, and its translated titles follow. Until now
  Tela missed such an edit.

## 2026-11-24

- **French is paused as a reading language.** `/meta`'s `limits.readingLanguages` lists the
  languages Tela translates into now, which no longer include `fr`. `fr` is still a valid `lang`
  everywhere, and the French titles and translations made before the pause are still sent and
  served, but nothing new is translated into French: asking for a body translation in `fr` answers
  `unavailable` unless one already exists (`ready`). An app should offer a member only the
  languages `/meta` lists. When French comes back, it is listed again.
- **An answer that names no `lang` passes over a member's French while it is paused**, and takes
  their interface language instead, as Tela's own reader does. `/v1/me` and the sync `profile`
  row still report the language the member chose. Naming `lang=fr` still gets the French titles
  made before the pause.

## 2026-11-19

- **`removed.articles` is no longer always empty.** When a blog changes its guids (a theme that
  starts writing permalinks with a trailing slash, a WordPress that moves from `?p=` links to
  addresses), Tela now recognizes each post by its title and link, and folds the copies it had
  already stored into the post that stays. Each copy's id comes in `removed.articles` of a pull;
  the member's read, like, recommendation and highlights come on the post that stays. The format
  did not change: an app that already handles `removed.articles` needs nothing new.

## 2026-10-30

- **A blog can be a path.** On a host many blogs share (`world.hey.com`, `buttondown.com`), each
  writer's blog is their path, and a few sections of a site are blogs of their own (Anthropic's
  Research and Engineering). A blog's `homeUrl` then carries that path
  (`https://world.hey.com/dhh`); before, every blog on such a host was one, at the host's origin.
  The field and its format did not change: derive a blog's address from `homeUrl` itself, not
  from its host.
- **Discovery at a site's own address** also offers the feeds of the blogs Tela lists in sections
  of it, and at a section's address that section's. The format did not change.

## 2026-10-28 (later)

- **Discovery finds a listed blog's feeds from the blog's address.** When an address declares no
  feed, is not a feed, or cannot be reached, `POST /v1/feeds/discover` may answer with the live
  feeds of the blog at its origin that Tela lists in Discover, which can live on another host, in
  place of the error (`not_a_feed`, `unreachable`) it gave before. The format did not change.
- **A tenth topic, `ai`.** `topics` and the `topic` filter of `/v1/discover/articles` and
  `/v1/discover/blogs` may carry it. Topics were always an open set of strings.

## 2026-10-28

- **Any member registers apps,** in Settings → Developer: Testing for the developer alone, then
  Live for everyone. The operator reviews apps when their developers ask. An app not reviewed is
  shown as "Not reviewed by Tela", may hold at most 100 members at once across its developer's
  unreviewed apps, and can't ask for the email address. Members can report apps.
- **The consent page** shows an unreviewed app's developer by their Tela handle. No route or
  format of v1 changed.

## v1 preview — 2026-10-27

The first version, for approved apps.

- **Connecting:** OAuth 2.1 for native apps, with PKCE (S256), a loopback or private-use scheme
  redirect, the consent page at `https://telaread.com/connect`, hour-long access tokens and
  refresh tokens swapped on every use, and revocation. Scopes `read`, `write` and `email`.
- **`/meta`**, `/v1/me` and `/v1/usage`.
- **Sync** (`/v1/sync`) with an opaque cursor, translation rows and titles in one reading language
  at a time, and fourteen row types; **mutations** (`/v1/mutations`), seventeen types, one answer
  each.
- **Bodies, translations and images:** `/v1/bodies`, the immutable objects at `/o/…`, and the
  image proxy at `/img/…`, with the daily limit on posts from blogs the member does not follow.
- **Translations:** asking (`POST /v1/translations`) and their status.
- **Adding feeds:** discovery, adding by address, and OPML import.
- **The public side:** Discover's five tabs, blog pages, profiles, blogrolls, search, and opening a
  public post with `/v1/articles/{id}`.

# Retaking the screenshots

How the screenshots in `public/assets/screenshots/` are made, so they can be taken again. The file names and sizes
are in `SCREENSHOTS.md`; keep them. The interface is captured from the running
site and its pixels are never edited or composited. Each desktop capture is then framed: placed in a browser window
mock-up (with a `yourcommunity.com` address) on the blue-violet gradient, rendered at 2x or more and reduced with an
exact box average (never LANCZOS), then run through `oxipng`; `pngquant` is kept only when `ssimulacra2` scores it 90
or more. The framing tools are in `/home/forhad/artifacts/spacebay/docs-shots/src/` (`shoot.mjs`, `build.mjs`,
`frame.css`, `finish.py`). Framed images carry `data-no-border` so the docs add no second border. The phone shots
(files with `mobile` in the name) are made by `phone.mjs` in the same folder: each is one landscape picture with the
same screen in light and dark mode, in two phone mock-ups. They are
optimised with `oxipng` only. Run it with the site named, because its default is the shared 8182 site:
`CONTAINER=<your container> BASE=<your site URL> ICON=<community icon attachment id> node phone.mjs`.

## Where the tools live

Everything is in `/home/forhad/projects/spacebay-demo/`:

- `seed/`: the PHP seed scripts (`boot.php` shared setup, then `seed1.php` to `seed4.php`, plus `fix.php`) and
  `make_posts.py` with `posts.json`. Run each with `wp eval-file`, in order.
  1. `seed1.php`: members, profiles, avatars, covers, spaces, topics.
  2. `seed2.php`: posts, comments and likes over the last two weeks.
  3. `seed3.php`: events, chats, reports, points and badges.
  4. `seed4.php`: live activity aimed at Emma, so the bell has content.
- `people.json`: the 31 members (login, name, headline, location, bio, avatar look).
- `avatars/`, `covers/`, `banners/`, `images/`, `shop/`: the artwork the seed uploads.
- `shots/`: the Playwright scripts (`lib.mjs` holds the shared setup; the others take the shots).
- `out/`: where the shots land (set `OUT` to change it).

The scripts expect the dev site at `http://127.0.0.1:8182`, a Chrome at `/usr/bin/google-chrome`, and Playwright
from the Playwright MCP install (see `shots/lib.mjs`).

## The demo community

- Name: **Creators Hub**. Site time zone `Europe/London`. Brand colour `#3f22ff`. English, light theme unless the
  file is a dark one.
- 31 members with English names (the names are fictional; the people in the photos are not those members). Their
  photos are from [Unsplash](https://unsplash.com) under the free Unsplash License; photographers and photo pages are
  listed in `/home/forhad/artifacts/spacebay/docs-shots/people/SOURCES.md`. The covers, post
  images and other illustrations were made by Kolpona.
- 8 spaces: Announcements, General, Introductions, Showcase, Product Ideas, Events & Meetups, Photography Club
  (private) and Beta Testers (secret).
- Profile fields: Company, Role and Portfolio.
- Two-factor sign-in is optional. Voice and video calls are on.

## Demo accounts

These are for a throwaway local demo site only. Never use them anywhere else.

| Account | Role | Password |
| --- | --- | --- |
| `emma` (Emma Clarke) | Administrator | `admin-test-pw` |
| every other member | Member | `demo-pw-2026` |

`shots/lib.mjs` logs in with these when a script names a user.

## Free and Pro shots

- **Free-plugin screenshots are taken with SpaceBay Pro deactivated.** Pro adds a **Shop** item to the navigation and
  shop strips to some pages, and the free docs must not show them.
- **Pro screenshots are taken with SpaceBay Pro active.** These are `plugins-row`, `messages-settings`,
  `admin-profile-fields`, `shop-admin`, `shop-page`, `admin-login-settings`, `account-security`, and the new Pro shots:
  calls, voice and PDF chats, badges, event limits, member shops, the Licence section and `premium-*`. The older chat
  shots are free-plugin shots, so they show no PDF page preview (that is Pro).
- Premium data comes from `premium.php`, the plan order from `buy.mjs`, the call shots from `call-docs.mjs`
  (all in the framing tools folder; run them on a throwaway site only).
- Pro data: the shop **Mercer Print Studio** (owner Sam Mercer) with 3 products and 1 more awaiting review, and 1
  pending shop request. This data is not in `seed/`; it is set up on the site before the Pro shots.

## Rules for every shot

- Chrome through Playwright, gravatar and web fonts blocked, the WordPress admin bar hidden on community pages.
- Desktop capture sizes differ per shot (see `shoot.mjs`); `SCREENSHOTS.md` lists the size of each framed file.
  Each phone screen is 430x932 at 4x; the finished light and dark pair is 2480x2192, shown at 1240x1096.
- Dates in the data are relative to today, so seed again and take all shots on the same day.
- Look at each file before it goes in: no real names, no emoji in the header greeting, nothing cut off.

## What the shots should show now

- `comments`: nested replies, each indented under the comment it answers.
- `account-emails`: the **Email me when…** list with all 8 tick boxes (messages, events and points on).
- `space-feed`: a space with a pinned post. The "From our members' shops" strip is Pro, so it is not in free shots.
- `messages`: an open group chat.
- `events-calendar`: the Calendar tab with a month calendar.
- `composer`: the title field, the text, two images, topics and the space picker.

## Before you publish

- Remove the demo site's leftover test posts and comments, and any extra users made for a shot.
- Run an image optimiser on the PNGs if one is installed (`pngquant` was not on the last machine).
- Update `SCREENSHOTS.md` if a "Should show" cell no longer matches.

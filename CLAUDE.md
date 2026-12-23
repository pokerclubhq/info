# CLAUDE.md

Help site for the Poker Club HQ app (Astro + Starlight), published at
https://pokerclubhq.github.io/info/. The app's code is in `../poker_timer`.

`npm run build` must pass before a commit (run `npm ci` first if
`node_modules` is missing). It doesn't check `#anchor` links, so check those
yourself when you add or rename a heading.

## Publishing

**Any push to `main` publishes the site.** Help for an app change waits until
the release with that change is on every store:

1. Commit it on local `main`, and say in the message which `poker_timer`
   commit or PR it needs.
2. Back it up right away: `git push origin main:next-release`. That publishes
   nothing. Leave out `-u`, so `git status` keeps showing what's waiting. If
   the push is rejected, find out why instead of forcing it.
3. Push `main` only when asked to publish. It publishes every waiting commit,
   so look at `git log origin/main..main` first.

## Pages

- Every page in `src/content/docs/` has a German twin of the same name in
  `src/content/docs/de/`. Change both.
- Name buttons, screens and settings exactly as the app does, in both
  languages: the German is in `../poker_timer/lib/translations.dart`.
- Link with the full path: `/info/alerts/#some-heading`, and
  `/info/de/alerts/#german-heading` in the German pages, whose anchors come
  from the German headings.
- A new page also needs a sidebar entry with a German label in
  `astro.config.mjs`. A renamed page needs a redirect there, since the app and
  old links point at its address.
- A page about scripting or layouts also belongs in the `customSets` in
  `astro.config.mjs`, the text files that AI assistants read.

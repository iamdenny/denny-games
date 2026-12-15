---
title: "ADR 0067 — Korean-default root entry and traditional-game home spotlight"
summary: "Root fallback opens Korean when no supported browser language matches; home leads with featured play, the daily challenge and Yutnori/Gonggi/Gomoku links."
read_when:
  - Changing initial locale selection, root metadata or home section order
---

# ADR 0067 — Korean-default root entry and traditional-game home spotlight

## Status

Accepted — 2026-12-16. Amends [ADR 0019](0019-browser-language-entry.md): the ordered browser-language match, explicit locale URLs, manual switching, query/fragment preservation and static bilingual fallback remain; only the no-match fallback and root presentation change.

## Context

Korean search visitors are a primary audience, but a root visit whose browser languages matched neither Korean nor English (including many crawlers and in-app browsers) fell back to English, and the static root document presented English first. On the home page, the daily challenge sat below every category preview and the twelve collection cards appeared before the editor picks, so featured play was not the first thing a visitor could act on.

## Decision

Keep matching `navigator.languages` in preference order: the first supported language (`ko` or `en`) still wins, so an explicit English preference opens `/en/`. When nothing matches, open `/ko/` instead of `/en/`. The static root document is Korean-first (Korean title, description lead, heading and primary button) with English copy and the English button retained, and it states the live registry game count from the catalogue data rather than a hard-coded number. Canonical (`/`), reciprocal `en`/`ko` hreflang, root `x-default`, ownership verification metadata and deep-page `x-default` behavior are unchanged.

Order the localized home as: intro with registry count and latest game-added date, featured quick play, compact daily challenge, a Yutnori/Gonggi/Gomoku spotlight linking to each player route, its rules guide and the traditional-games collection, editor picks, collection cards, learn-to-play links, then category previews. The spotlight uses plain link cards, not catalogue game cards, so editor-pick and category card counts stay exact. The traditional-games collection titles name Yutnori and Gonggi in both locales, and a bilingual Gomoku rules guide (`guides/gomoku-rules`) joins the existing Yutnori, Gonggi and Jegichagi guides.

Soften device-testing copy without changing its facts: touch/keyboard play is presented as ready in the browser, while physical phones, controllers and Tesla browsers are described as still being checked with results that may vary by device. No compatibility claim is added.

## Consequences

Unsupported-language and language-less root visits land on the Korean home; English-preference visitors are unaffected. Search engines still see the same canonical and hreflang set, so no URL migration is needed. Home visitors reach featured play, today's challenge and the traditional games before the long collection and category lists.

## Verification

`tests/e2e/locale-entry.spec.ts` covers Korean/English preference order, unsupported (`ja-JP`) and empty-language fallback to Korean, query/fragment preservation, explicit routes, manual switching, back navigation and JavaScript-disabled links/metadata. Run `npm run verify` plus the home, editorial, collection-preview and compact-layout browser specs before release; read back the deployed root and both localized homes afterward. Implementation and automated checks do not prove search ranking, indexing or physical-device behavior.

---
id: lurk-squads
title: Lurk Squads
description: Open and close your own groups of live Twitch streams. A browser extension published on the Chrome Web Store
featured: false
mockData: false
date: 2026-12-31
order: 4
technologies:
  - TypeScript
  - React 19
  - WXT
  - Manifest V3
  - Vitest
  - Stryker
  - Playwright
liveUrl: https://squads.rogeriodocarmo.com/
images:
  - /images/projects/lurk-squads-live.png
  - /images/projects/lurk-squads-pick.png
  - /images/projects/lurk-squads-groups.png
---

## Overview

Lurk Squads is a browser extension that opens and closes your own groups of live Twitch channels, so you don't have to manage them one tab at a time.

You group the channels, and it opens only the ones that are live, muted, as a named tab group or in a new window. One click closes a group, the streams that went offline or everything the extension opened. The interface is available in English and Brazilian Portuguese.

## Status

Lurk Squads is published on the [Chrome Web Store](https://chromewebstore.google.com/detail/lurk-squads/fhnhclhcgjiafmfkbkaikiangbadnmeh).

## Key Features

- **Live channels only**: the popup shows who is live in each group before you open anything
- **You stay in control**: tabs open muted, nothing opens by itself and your other tabs are left alone
- **Drops mode**: keeps one stream of a group open at a time. It does not claim rewards and cannot promise that progress counts
- **Your groups are yours**: export them to a file, import them again and, if you want, sync them through your browser
- **Private by default**: no server of its own, no analytics, no ads and no error reports

## Engineering

- TypeScript and React 19 on [WXT](https://wxt.dev/), targeting Manifest V3
- Unit tests with Vitest
- Mutation testing with Stryker
- End-to-end tests with Playwright

## Links

- [Chrome Web Store](https://chromewebstore.google.com/detail/lurk-squads/fhnhclhcgjiafmfkbkaikiangbadnmeh)
- [Home page](https://squads.rogeriodocarmo.com/)
- [Privacy policy](https://squads.rogeriodocarmo.com/privacy-policy.html)

Lurk Squads is an independent project, not affiliated with or endorsed by Twitch.

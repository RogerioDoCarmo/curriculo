---
id: 3ds-legacy-page-post
platform: linkedin
kind: post
title: "Running my resume site on a 2011 Nintendo 3DS"
description: "A plain-HTML version of my resume site, built to load in the original Nintendo 3DS browser — plus the GitHub Pages HTTPS/Let's Encrypt trust story behind it."
url: "https://lnkd.in/p/d4jG8xfR"
image: /images/posts/3ds-legacy-page-post-cover.webp
language: pt-BR
featured: true
date: "2026-12-01"
---

I built a version of my resume site that runs in the original Nintendo 3DS browser (2011): plain HTML, no CSS, no JavaScript, generated from the same content as the main site and published separately on GitHub Pages, with its own subdomain and HTTPS certificate.

The most interesting part was HTTPS: GitHub Pages took over 24 hours to issue the certificate, and even once it was ready, the 3DS doesn't recognize Let's Encrypt as a certificate authority — it postdates the device — so it loads with a security warning, but it loads.

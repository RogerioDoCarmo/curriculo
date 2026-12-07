---
id: 3ds-legacy-page-post
platform: linkedin
kind: post
title: "Rodando meu currículo num Nintendo 3DS de 2011"
description: "Uma versão em HTML puro do meu site, feita pra carregar no navegador original do 3DS — e a história de HTTPS/Let's Encrypt por trás do GitHub Pages."
url: "https://lnkd.in/p/d4jG8xfR"
image: /images/posts/3ds-legacy-page-post-cover.webp
language: pt-BR
featured: true
date: "2026-12-01"
---

Criei uma versão do meu site que roda no navegador original do Nintendo 3DS (2011): HTML puro, sem CSS e sem JavaScript, gerado a partir do mesmo conteúdo do site principal e publicado à parte no GitHub Pages, com subdomínio e certificado HTTPS próprios.

A parte mais interessante foi o HTTPS: o certificado do GitHub Pages demorou mais de 24h pra ser emitido, e mesmo pronto, o 3DS não reconhece a Let's Encrypt como autoridade certificadora — ela é posterior à época do aparelho — então ele carrega com um aviso de segurança, mas carrega.

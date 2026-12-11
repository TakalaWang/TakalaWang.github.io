---
title: 幕間 OnStage TW：把台灣的戲劇演出整合在同一個地方
description: 為了不用每天輪流刷六個售票網站，我做了一個整合台灣戲劇演出的網站，順便記錄它是怎麼運作的。
published: 2026-12-11
tags: [Side Project, Theatre, SvelteKit]
category: Projects
image: ./og.png
draft: false
---

這篇想介紹一個我做了一段時間的 side project：[幕間 OnStage TW](https://onstage.takalawang.dev/)，一個整合台灣戲劇演出的網站。

## 為什麼要做這個

喜歡看戲的人應該都有這種經驗：台灣的戲劇演出分散在一堆售票平台上。OPENTIX 兩廳院、udn 售票網、寬宏、年代、KKTIX、Accupass 活動通……每個平台各賣各的，想知道這個月有什麼戲可以看、哪一檔什麼時候開賣，就只能每個網站輪流點進去翻。

而且售票網站大多是什麼都賣，演唱會、展覽、講座混在一起，要從裡面挑出戲劇演出其實蠻累的。

所以我就想：既然資料都是公開的，那就把它們抓下來，整理到同一個頁面上吧。

## 它可以做什麼

![幕間 OnStage TW 首頁：卡片列出各售票平台的戲劇演出，上方可依縣市、分類、售票系統、日期與票價篩選](./home.jpg)

[幕間](https://onstage.takalawang.dev/) 目前會從上面六個售票平台抓演出資料，只收戲劇類：舞台劇、音樂劇、戲曲、偶戲、兒童親子劇、相聲、喜劇等等，演唱會和音樂會則排除在外。

- **一頁看完所有演出**：可以用關鍵字、縣市、類型、日期、票價篩選，也可以只看有青年席的場次。
- **[月曆](https://onstage.takalawang.dev/calendar)和[地圖](https://onstage.takalawang.dev/map)**：用月曆看哪幾天有戲，或用地圖看自己附近有哪些演出。
- **開賣提醒**：每檔演出都可以加入行事曆，有開賣時間的話會一起加上提醒。
- **RSS 訂閱**：可以訂閱全部，或只訂閱某個類型、某個售票平台的新演出，不用留 email。
- **收藏**：看到有興趣的先收藏起來，之後再回來看。

本站不賣票，點「前往購票」會直接連到原本的售票平台。

## 技術上怎麼做的

整個網站是純靜態的，沒有資料庫也沒有後端：

1. GitHub Actions 每天跑兩次爬蟲，從各售票平台抓資料。有些平台有公開的 JSON API，有些要解析 HTML 或頁面裡的 schema.org 結構化資料。
2. 抓下來的資料會整理成統一的格式，依劇名分類，再把場館對應到縣市，最後輸出成 JSON、RSS 和 sitemap。
3. 資料 commit 回 repo 之後，Vercel 會自動重新部署，用 SvelteKit 把每一檔演出都預先產生成獨立頁面。

前端用的是 SvelteKit（Svelte 5）、Tailwind CSS 和 Leaflet。程式碼都開源在 [GitHub](https://github.com/TakalaWang/OnStage)，如果有發現資料錯誤或想要的功能，歡迎直接開 issue。

## 最後

這個網站最初只是想解決自己找戲很麻煩的問題，現在每天都會自動更新。如果你也常常在找最近有什麼戲可以看，歡迎來用用看：**[onstage.takalawang.dev](https://onstage.takalawang.dev/)**。

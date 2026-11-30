# ContentForge

A content automation engine. It reads structured data from a website's codebase, renders branded images, writes captions and publishes to Instagram, Pinterest, X and Facebook on a schedule. It is a standalone Node.js service with a React dashboard, built for a live brand I run.

The source code is private. This page describes how it works in outline.

![ContentForge](images/hero.png)

## At a glance

Figures as of November 2026.

| Measure | Value |
|---|---|
| Platforms | 4 |
| Instagram card templates | 8 |
| Visual themes | 4 |
| Pinterest pin templates | 14 |
| Post formats for X | 7 |
| Dashboard pages | 15 |
| Assets generated | 3,500+ |
| Monthly organic social reach of the brand | 700,000+ |

## How it works

![Pipeline](images/architecture.png)

1. **Source data.** The engine loads the website's typed content files directly, so there is no second copy to keep in step.
2. **Extractors.** Each platform has its own rules for turning that data into posts.
3. **Rendering.** HTML templates become high resolution images in a headless browser.
4. **Checks.** Type size, text length and script encoding are checked before an image is accepted.
5. **Queue.** Posts move from draft to queued to published. Failed posts are retried with increasing delays.
6. **Publishing.** The scheduler stays inside each platform's posting limits.

## Direct messages

An AI responder built on Claude answers Instagram and Facebook messages and comments. It works in English, Hindi and Hinglish, and handles one message at a time for each person so two replies cannot collide.

## Dashboard

A React dashboard for generating content, managing the schedule and queue, connecting accounts and reviewing messages, with live progress while images render.

## Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js, Express 5 |
| Rendering | Puppeteer, Sharp |
| Dashboard | React 19, TypeScript, Vite |
| Scheduling | node-cron |
| AI | Claude |
| Platforms | Meta Graph API, Pinterest API, X API |

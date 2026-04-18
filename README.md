# YesCaptcha Extension: Solve reCAPTCHA & hCaptcha Automatically, Free to Start

---

Every time you're in the middle of something — registering an account, scraping a few pages, running an automation script — a captcha shows up. It just sits there, grid after grid of blurry fire hydrants and crosswalks, waiting for you to click. And if you're doing this manually across dozens of tabs or thousands of requests, you start to feel like the internet was personally designed to slow you down.

That's the problem. And the YesCaptcha extension is one of the more practical answers to it.

This guide walks through what the extension actually does, how it fits into YesCaptcha's broader service, how to get it running, and whether the pricing makes sense for your use case.

---

## Why Captchas Become a Genuine Problem

For a casual user visiting one website once, a captcha is a five-second inconvenience. But the moment you're doing anything at scale — batch account creation, automated login flows, web scraping, QA testing, or even just filling out a lot of forms — captchas become a serious operational bottleneck.

The common pain points look like this:

- **Volume**: Solving 500 reCAPTCHAs by hand is not a workflow, it's punishment.
- **Automation pipelines break**: If your script hits a captcha and has no handler, the whole job stops.
- **Different captcha types**: reCAPTCHA V2, V3, hCaptcha, Cloudflare Turnstile, FunCaptcha — each has different behavior and requires different handling logic.
- **No-code users are stuck**: If you don't want to build an API integration, you're usually out of luck unless there's a browser extension.

The last point is where the YesCaptcha extension steps in as a direct solution.

---

## Root Cause: No Easy In-Browser Automation

Most captcha-solving services are API-first. That's great for developers who want to hook into a Python script or Node.js automation. But if you just want captchas to stop appearing while you work inside a browser — clicking through pages, filling forms, logging into sites — API-based solutions require extra setup that many users don't want to deal with.

The YesCaptcha extension solves this by running entirely inside your browser. No code required. It watches for captcha challenges on the pages you visit, sends them to the YesCaptcha recognition service, gets back the solution, and handles the click for you — automatically. You just… browse, and the captchas disappear.

---

## The Solution: YesCaptcha Extension Overview

YesCaptcha is a captcha-solving service that offers both an API (for developers) and a browser extension (for everyone else). The extension is the no-code entry point into the service.

Here's a quick breakdown of what it covers:

**Supported captcha types:**
- reCAPTCHA V2 (standard and enterprise)
- reCAPTCHA V3 (including enterprise variant)
- hCaptcha (protocol and image recognition)
- Cloudflare Turnstile
- Cloudflare 5-second shield (CloudFlareTask)
- FunCaptcha image recognition
- ImageToText (English/numeric characters)
- AWS Captcha (added in v1.2.0)
- bcaptcha (added in v1.2.4)

**Supported browsers:**
- Chrome (primary, recommended — auto-updates via the Web Store)
- Firefox (via Firefox Add-ons)
- Kiwi Browser on Android (supports Chrome extensions)
- Fingerprint browsers like BitBrowser

The extension itself is free to download. You pay for points, which are consumed each time the service solves a captcha.

👉 [Get started with YesCaptcha — register for 1,500 free points](https://yescaptcha.com/i/0WXxe1)

---

## How the YesCaptcha Extension Works — Step by Step

Here's the actual setup process. It takes about three minutes.

**Step 1: Create a YesCaptcha account**

Head over through the link and register. New users receive 1,500 points on signup (enough for around 100 reCAPTCHA V2 solves at 15 points each) — contact customer service to claim the bonus after registering.

**Step 2: Get your ClientKey**

After logging in, locate your ClientKey in the dashboard. This is the credential that links your browser extension to your account balance.

**Step 3: Install the extension**

For Chrome, open the Chrome Web Store and search for "YesCaptcha assistant." The current version is **1.3.5** (updated March 23, 2026) and has over 100,000 users. Click "Add to Chrome."

For Firefox, visit the Firefox Add-ons store and install the YesCaptcha assistant add-on directly.

**Step 4: Paste your ClientKey**

Click the extension icon in your browser toolbar, open the settings panel, and paste in your ClientKey. That's it.

**Step 5: Browse normally**

When the extension detects a captcha on any page you visit, it automatically sends the challenge to the YesCaptcha cloud recognition service, receives the solution, and completes the interaction — including simulating the click when required. You don't press anything.

👉 [Register your YesCaptcha account and start solving captchas automatically](https://yescaptcha.com/i/0WXxe1)

---

## Full Plan & Pricing Comparison

YesCaptcha uses a **points-based pay-as-you-go model**. There are no fixed monthly plans — you top up your account balance, and the service deducts points as captchas are solved. The exchange rate is **1,000 points per 1 CNY (yuan)**.

The more you top up cumulatively, the higher your VIP level — and the more bonus points you receive on every subsequent top-up.

### Task Type Pricing Table

| **Captcha Task Type** | **Description** | **Points per Solve** | **Get Started** |
|---|---|---|---|
| ImageToTextTask (Muggle) | Short English/numeric image text | 2 points |  [Start solving](https://yescaptcha.com/i/0WXxe1) |
| ImageToTextTask (M1) | Longer or complex image text | 15 points |  [Start solving](https://yescaptcha.com/i/0WXxe1) |
| NoCaptchaTaskProxyless | reCAPTCHA V2 — returns response token | 15 points |  [Start solving](https://yescaptcha.com/i/0WXxe1) |
| RecaptchaV2TaskProxyless | reCAPTCHA V2 alternate method | 20 points |  [Start solving](https://yescaptcha.com/i/0WXxe1) |
| RecaptchaV2EnterpriseTaskProxyless | Enterprise reCAPTCHA V2 | 20 points |  [Start solving](https://yescaptcha.com/i/0WXxe1) |
| ReCaptchaV2Classification | reCAPTCHA V2 image recognition (returns click coordinates) | 6 points |  [Start solving](https://yescaptcha.com/i/0WXxe1) |
| RecaptchaV3TaskProxyless | reCAPTCHA V3 — frictionless, returns response value | 20 points |  [Start solving](https://yescaptcha.com/i/0WXxe1) |
| RecaptchaV3TaskProxylessM1 | reCAPTCHA V3 enhanced method | 25 points |  [Start solving](https://yescaptcha.com/i/0WXxe1) |
| RecaptchaV3TaskProxylessK1 | reCAPTCHA V3 customized (contact before use) | 20 points |  [Start solving](https://yescaptcha.com/i/0WXxe1) |
| RecaptchaV3EnterpriseTaskProxylessK1 | Enterprise reCAPTCHA V3 customized | 25 points |  [Start solving](https://yescaptcha.com/i/0WXxe1) |
| HCaptchaTaskProxyless | hCaptcha — returns response token | 30 points |  [Start solving](https://yescaptcha.com/i/0WXxe1) |
| HCaptchaClassification | hCaptcha image recognition (returns click coordinates) | 8 points |  [Start solving](https://yescaptcha.com/i/0WXxe1) |
| FunCaptchaClassification | FunCaptcha image recognition | 3 points |  [Start solving](https://yescaptcha.com/i/0WXxe1) |
| TurnstileTaskProxyless | Cloudflare Turnstile — returns response token | 25 points |  [Start solving](https://yescaptcha.com/i/0WXxe1) |
| TurnstileTaskProxylessM1 | Cloudflare Turnstile enhanced | 30 points |  [Start solving](https://yescaptcha.com/i/0WXxe1) |
| CloudFlareTaskS2 | Cloudflare 5-second shield — returns cookie values | 25 points |  [Start solving](https://yescaptcha.com/i/0WXxe1) |

### VIP Level & Bonus Points Table

The VIP system rewards cumulative top-ups. Every recharge after reaching a VIP level earns bonus points at that tier's rate.

| **VIP Level** | **Cumulative Top-Up Required** | **Bonus Ratio** |
|---|---|---|
| VIP 1 | ¥10 | +2% bonus points |
| VIP 2 | ¥100 | +5% bonus points |
| VIP 3 | ¥500 | +8% bonus points |
| VIP 4 | ¥1,000 | +10% bonus points |
| VIP 5 | ¥2,000 | +15% bonus points |
| VIP 6 | ¥3,000 | +20% bonus points |
| VIP 7 | ¥6,000 | +25% bonus points |
| VIP 8 | ¥12,000 | +30% bonus points |

To illustrate: if you top up ¥1,000 in a single transaction, you automatically reach VIP 4 and receive a 10% bonus — meaning ¥1,000 worth of points becomes ¥1,100 worth. The upgrade is calculated cumulatively, so multiple smaller top-ups that add up to the threshold also qualify.

If you registered through a referral link, you may start at a higher VIP level automatically depending on the referrer's tier.

---

## What Works Well and What to Watch Out For

Let's be direct about what users actually report.

**What users like:**

- The extension is genuinely fast once set up. For reCAPTCHA V2, most solves complete in a few seconds.
- The setup is minimal — ClientKey plus install, that's it.
- It works across Chrome, Firefox, and Android (via Kiwi Browser), which covers most use cases.
- The point system is flexible. You pay only for what you use, with no monthly commitment.
- The free starting points let you try it before spending anything.
- Active development — version 1.3.5 shipped in March 2026 with continued improvements.

**Known limitations users have flagged:**

- Cloudflare challenges can be inconsistent. Some users report the extension doesn't always complete Cloudflare checks reliably, particularly on certain configurations.
- No support for Geetest, some Chinese-market captcha variants, and site-specific custom implementations (e.g., certain crypto exchanges).
- The extension solves captchas automatically without a manual trigger option — some users want to control *when* it fires rather than having it always-on.
- Firefox version has fewer reviews and appears to be a lighter port compared to the Chrome version.
- The FuncaptchaTaskProxyless protocol interface is currently offline and not recommended for use; the image recognition variant (FunCaptchaClassification) still works.

---

## Getting Started: The Practical Path

If you're not a developer and just want captchas to stop interrupting your browser sessions, the extension is the right starting point. Register, get your ClientKey, install the Chrome extension, paste the key in, and you're done.

If you hit a captcha type that isn't working, or you want more control over the solving process, the full API documentation is available and the support team is reachable via WeChat, QQ, WhatsApp, LINE, and Telegram (hours: 9 AM–9 PM UTC+8).

For developers looking to integrate captcha solving into automation scripts, the same YesCaptcha account and ClientKey that powers the extension also works with Python, Node.js, Go, and C# SDKs — so you can start with the extension to test the service, then move to API integration when you need it.

👉 [Create your YesCaptcha account and claim your 1,500 free points](https://yescaptcha.com/i/0WXxe1)

---

## Summary

The YesCaptcha extension solves a real problem in the most direct way possible: install it, give it your key, and captchas in your browser handle themselves. It supports the most commonly encountered captcha types — reCAPTCHA V2/V3, hCaptcha, Cloudflare Turnstile — and the point-based pricing means you're only paying for what actually gets solved.

For users who run into captchas frequently during manual browsing or light automation work, this is one of the more hassle-free options available. The free entry points make it easy to test, and the VIP tier system rewards heavier usage with meaningful discounts.

It's not perfect for every site or every captcha type. But for the ones it does handle, it mostly just works — and that's exactly what you want from a tool like this.

👉 [Get the YesCaptcha extension and start solving automatically](https://yescaptcha.com/i/0WXxe1)

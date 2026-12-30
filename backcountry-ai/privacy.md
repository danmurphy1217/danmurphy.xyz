---
layout: doc
title: Backcountry AI — Privacy Policy
subtitle: "Effective Date: December 30, 2026"
permalink: /backcountry-ai/privacy/
---

Backcountry AI is designed as an **offline-first** iOS companion for ski touring, hiking, backpacking, and alpine travel. This Privacy Policy explains what information the app handles, when network requests occur, and how you control your data.

## Summary

- **No account required:** Backcountry AI does not require registration, sign-in, or cloud sync.
- **Local-only storage & on-device AI:** Your chats, trips, packing lists, GPX/KML routes, gear locker entries, and offline guides stay on your iPhone. AI inference runs locally on your device.
- **No ads or tracking:** Backcountry AI includes zero third-party advertising SDKs, zero analytics SDKs, and zero cross-app tracking.

## 1. Data Stored Locally on Your Device

All personal app data—including chat messages, trips, notes, packing checklists, imported GPX/KML routes, gear details, offline care guides, and cached weather or avalanche summaries—is stored locally on your iPhone. This data is never uploaded to our servers or synced to a cloud account.

## 2. On-Device AI Model

During initial setup on Wi-Fi, Backcountry AI downloads a quantized open-weight language model from Hugging Face directly to your iPhone. Once downloaded, all AI responses are generated locally on-device with zero cloud inference.

## 3. Optional Online Lookups (When Connected)

When your device is offline or in Airplane Mode, Backcountry AI makes **zero network requests**.

While you have an internet connection and explicitly ask for live information or tap a refresh action, the app may make the following network requests:

- **Weather, snowpack, and avalanche forecasts:** Requests public forecasts and sensor observations from **NOAA / National Weather Service**, **USDA SNOTEL**, and **Avalanche.org**. If you request conditions near your location, the app sends rounded regional coordinates (~1 km precision) rather than exact GPS coordinates.
- **Web search for gear care and backcountry info:** When online web search is enabled and needed to answer a question (such as finding care or repair steps for a specific piece of gear), your search query is sent through a stateless proxy to our search provider (Tavily) to return public web snippets. Queries are not tied to an account, device identifier, or user profile, and are not stored on our servers.

## 4. Location Data

Location access (`When In Use`) is requested **only on demand** when you:

1. Tap **Get GPS** inside the Emergency / Rescue Draft tool or ask for your coordinates, or
2. Request local weather or avalanche conditions while online.

Backcountry AI never collects location in the background, never tracks your movement history, and never stores your location on external servers.

## 5. Diagnostics and Feedback

Backcountry AI maintains a small, bounded local diagnostic log on your device to help troubleshoot issues. These diagnostics never leave your iPhone unless you manually tap **Help → Send Feedback** and choose to share them via the iOS Share sheet or email.

## 6. Data Retention and Deletion

Because your data is stored strictly on your device, you remain in full control:

- You can edit or delete individual trips, gear items, or chats inside the app at any time.
- Deleting Backcountry AI from your iPhone permanently deletes all locally stored app data and downloaded model files.

## 7. Children's Privacy

Backcountry AI does not knowingly collect personal information from children under 13 (or the applicable age of digital consent in your jurisdiction).

## 8. Changes to This Policy

If we update this Privacy Policy, we will revise the effective date above and publish the updated version at this URL.

## 9. Contact

If you have any questions about this Privacy Policy or Backcountry AI, contact Dan Murphy at [danielmurph8@gmail.com](mailto:danielmurph8@gmail.com).

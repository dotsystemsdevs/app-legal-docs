# Privacy Policy

**Slothy – Today & Tomorrow Tasks**

*Last updated: December 1, 2026*

## Overview

Slothy ("we", "our", or "the app") is committed to protecting your privacy. This policy explains how we handle your information.

## Information We Collect

**We do not collect personal data.**

All task data stays on your device:

- **Tasks**: Titles, emoji, and completion status
- **Settings**: Task limit per list, notification preferences, and usage counters (e.g. tasks completed, procrastinated)

We never have access to your task content or personal information.

## Anonymous Analytics

We use **PostHog**, an analytics service hosted in the European Union, to understand how the app is used in aggregate. This helps us improve Slothy.

**What is tracked:**

- App opened
- Device language
- Approximate country and region, worked out from the connection when an event arrives. The IP address itself is not stored
- Onboarding started and completed
- Task created, completed, moved, or deleted (event only, no task content)
- Reminder enabled or disabled
- Taps on 22 named buttons, sent as a fixed button name plus the name of the screen it was on (for example "today_add" on "today"). No button label and no text you typed is ever sent
- Screen views, sent as a fixed screen name (for example "settings") each time you open a screen
- Errors, sent as a fixed place token for where the app caught it, the error's class name and a code of one to three digits. Never the error message and never a stack trace, since a message could contain a task title
- App version, build number and platform (iOS or Android), and a flag that marks the developer's own test phones
- An **installation ID**: sixteen random bytes generated on first run and stored on your device. It is not derived from your hardware or from anything about you, and it is deleted when you uninstall the app. Without it we cannot tell whether the same phone came back the next day, which is the only way to know whether the app is worth keeping.

**What is NOT tracked:**

- No personal data (name, email, phone, etc.)
- No IP addresses (PostHog is set to discard them)
- No location: PostHog's IP-based location lookup is switched off
- No screen recordings and no session recording. Taps and screens are sent only for the named buttons and fixed screen names listed above, never captured automatically
- No hardware identifiers such as Android ID, IMEI, MAC address or advertising ID
- No task titles or content

Analytics data carries no name, email or hardware identifier, so we cannot work out who you are from it. PostHog is GDPR-compliant, hosts data in the European Union, keeps no identifier of its own on your device, and records no sessions. You can turn analytics off at any time in Settings → Anonymous usage stats. When it is off nothing is sent, including the installation ID. Learn more at [posthog.com](https://posthog.com).

## Where Your Data Is Stored

- Task data is stored **only on your device** (local storage / AsyncStorage)
- We do not have access to your tasks or settings
- Uninstalling the app removes all local data from your device
- Anonymous analytics data is stored by PostHog on servers in the European Union

## Notifications

- Slothy can send **local notifications** as daily reminders
- Notifications are **opt-in**, you choose to enable them during onboarding or in settings
- Notification scheduling happens entirely on your device
- No push notification tokens are sent to our servers

## Third Parties

- **PostHog** (analytics) — EU-hosted, anonymous usage events only, IP addresses discarded, no recordings. [Privacy policy](https://posthog.com/privacy)
- **RevenueCat** (purchases) — manages your purchase and subscription status. Slothy has no sign-up, so RevenueCat assigns an anonymous app user ID to the install and receives your purchase history and basic device information. It never receives your tasks. [Privacy policy](https://www.revenuecat.com/privacy)
- **Apple App Store / Google Play** — process the payment itself. We never see your payment details
- We do not use advertising SDKs
- We do not sell or share your data

## Identifiers

Two identifiers leave the device: the analytics installation ID described above, and the anonymous app user ID that RevenueCat assigns to the install. Neither is tied to your name, your email or your hardware, and both disappear when you uninstall the app. This is what our Google Play Data safety declaration lists as "Device or other IDs", collected for app functionality and analytics, and never shared with other companies for their own purposes.

## Data Deletion

Slothy keeps your tasks on your device only, so deleting them is immediate and entirely in your hands:

- **Your tasks, statistics and settings**: open Slothy and go to Settings → Reset app, or uninstall Slothy. Both remove everything from the device straight away. There is no copy on any server, so nothing is left behind and no retention period applies.
- **Anonymous usage statistics**: turn them off at any time in Settings → Anonymous usage stats. Nothing further is sent, including the installation ID. Data already collected carries no name, email or hardware identifier, so we cannot work out who you are from it. To ask us to delete the events tied to your installation ID, email hello@stackpine.app and we will handle the request within 30 days.
- **Purchases**: your purchase is held by Apple or Google against your store account, not by us. Deleting it is done through the store, and removing it would also remove your access to what you paid for.

## Your Rights

- You can delete all local data by uninstalling the app
- Analytics data carries no name, email or hardware identifier, so it cannot be linked to you
- For questions about this policy, contact us (see below)

## Children's Privacy

Slothy is not directed at children under 13. We do not knowingly collect data from anyone.

## Changes to This Policy

We may update this policy occasionally. The "Last updated" date at the top will change. Continued use of the app after changes means you accept the updated policy.

## Contact

**Email**: hello@stackpine.app
**Developer**: Stackpine

---

*This app is developed by Stackpine.*

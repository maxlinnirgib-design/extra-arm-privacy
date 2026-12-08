# Privacy policy (draft for publishing)

This is the text to publish at the URL linked from the Play Console listing and from the app's Settings → About → Privacy policy. The owner chooses the host (GitHub Pages is fine) and the final URL; the app reads that URL from one string resource, `privacy_policy_url` in `app/src/main/res/values/strings.xml`.

Publish it as a plain page, then replace the placeholder URL in that string resource and in `docs/store-listing.md`.

---

# Extra Arm privacy policy

**Last updated: 7 December 2026**

Extra Arm ("the app") is published by **Maxlin Emmanuel Nirgi-Bless** ("we"). This policy explains what the app does with your information. The short answer: it collects nothing.

## What the app collects

Nothing. Extra Arm has no account, no sign-in, no analytics, no advertising, no crash reporting and no usage tracking. We do not collect your name, email address, location, contacts, files, device identifiers or Bluetooth device names.

## What stays on your phone

Extra Arm stores a small number of settings on your device only:

- your chosen theme, cursor speed, scroll speed and other preferences;
- the name and address of the PC you last paired with, so the app can reconnect;
- the shortcut decks you have edited;
- a cached copy of whether you own Extra Arm Pro, so the app works offline.

This information never leaves your phone. Uninstalling the app deletes it. The app also does not take part in Android's automatic backup (`android:allowBackup="false"`).

## Bluetooth

Extra Arm connects to your PC as a standard Bluetooth input device (mouse, keyboard and pen tablet). The only thing sent over that link is the input you generate: pointer movement, clicks, scrolls, key presses and pen positions. The PC sees these as normal input events. Nothing is sent to us or to any server.

## Purchases

Extra Arm Pro is bought through Google Play Billing. The purchase is processed by Google; we never see your payment details. Google's handling of that transaction is covered by the [Google Privacy Policy](https://policies.google.com/privacy). The app only learns from Google Play whether the product is owned.

## Permissions

- **Nearby devices (Bluetooth):** needed to pair with your PC and send input.
- **Notifications:** used only for the ongoing "connected to your PC" notification required by Android for a foreground service.

The app asks for nothing else.

## Children

Extra Arm is not directed at children and collects no information from anyone.

## Changes

If a future version ever needs to handle data differently, this policy will be updated before that version is released, and the effective date above will change.

## Contact

Questions about this policy: **maxlinnirgib@gmail.com**

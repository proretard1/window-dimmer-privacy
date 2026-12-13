# Window Dimmer Privacy Policy

**Chrome and Firefox browser extension**  
**Effective date:** December 13, 2026  
**Developer:** Proretard  
**Contact:** [mintrese@proton.me](mailto:mintrese@proton.me)

> **Privacy at a glance:** Window Dimmer handles some webpage, media, tab and settings information locally because it needs that information to adjust the appearance of the pages you choose to view. The extension does not send this information to the developer or an analytics, advertising or telemetry service.

## 1. What Window Dimmer does

Window Dimmer lets you adjust the visual appearance of webpages and supported media, including brightness, contrast, warmth and saturation. It can apply different settings to tabs, browser windows and saved website rules, and can activate profiles on a schedule.

## 2. Information handled locally

### Open tab URLs and page origins

The extension reads URLs and origins from open browser tabs as needed to identify supported webpages, select saved site rules, and apply the correct tab- or window-scoped settings. For saved site rules, the site origin is stored locally with the appearance preferences.

Window Dimmer does **not** build a browsing-history log, retain a list of visited pages, or send tab URLs or origins to the developer.

### Webpage and media rendering

Content scripts operate on supported webpages and embedded frames to apply the visual effects selected by the user. For independent media controls, the extension identifies supported image and video elements and their on-page display geometry so it can adjust media separately from the surrounding webpage.

This is local page processing. The extension does not upload page text, images, video, audio, URLs or media content.

### Preferences, profiles and scoped settings

Appearance preferences, custom themes, profiles, schedules, interface layouts and saved site rules are stored locally using the browser's extension storage.

Chrome uses `chrome.storage.local` for persistent preferences and `chrome.storage.session` for temporary tab- and window-scoped state. Session storage lifetime is governed by Chrome.

### Local diagnostics

For troubleshooting, the extension keeps up to **20 startup snapshots** containing timestamps and elapsed times in local extension storage.

The background process also keeps up to **100 event labels and timestamps** in memory. These are reset when that process restarts.

These diagnostic records do not contain URLs, page content, tab or window identifiers, or profile values. A user may explicitly download diagnostics from Settings; the file is saved locally and is not automatically sent anywhere.

## 3. Export, import and deletion

- Users can manually export preferences, profiles, schedules and layout settings as a JSON file. The file is saved to a location selected by the user and remains under the user's control.
- Importing a JSON backup is also user-initiated and replaces the corresponding preferences. Site rules and temporary session state are not included in that backup.
- Saved site rules can be removed in the extension's Settings.
- Persistent preferences remain in extension storage until changed or cleared. Uninstalling the extension or clearing its storage may remove those preferences.
- Temporary tab- and window-scoped state uses Chrome session storage; its retention and clearing are controlled by Chrome's storage lifecycle.
- Exported JSON files are not accessible to the developer. Users can delete them using their own device's file manager.

## 4. Collection, transmission and sharing

All information described in this policy is handled on the user's device for Window Dimmer's single purpose: providing user-selected visual adjustments and scoped settings for webpages and supported media.

- No webpage URLs, origins, page content, media, settings or diagnostics are automatically transmitted to developer-operated servers.
- The extension contains no analytics, advertising trackers or developer-operated telemetry service.
- The extension does not sell or share locally handled information with third parties.
- The extension does not use the information it handles for advertising, profiling or purposes unrelated to its visual-adjustment functionality.

## 5. Permissions

Window Dimmer requests the browser permissions needed for its existing features:

- **tabs** — identify open tabs and windows and read page URLs and origins for scoped settings.
- **storage** — retain preferences and profiles locally.
- **alarms** — evaluate user-configured schedules.
- **contextMenus** — offer a toolbar recovery command.
- **scripting** — reconnect the extension's packaged content scripts to permitted open pages.
- **HTTP and HTTPS host access** — apply visual adjustments on supported webpages and embedded frames.

These permissions support the extension's user-facing features and are not used for browsing surveillance.

## 6. Optional external support link

The extension includes an optional [Buy Me a Coffee support link](https://www.buymeacoffee.com/proretard). It opens only when the user explicitly clicks it.

The external provider then handles any information the user chooses to provide under its own privacy and payment policies. Window Dimmer does not process donations or payment details.

## 7. Limited use commitment

Information handled by Window Dimmer is used only to provide and maintain the extension's disclosed single purpose. It is not sold, used for advertising, or transferred to third parties.

No human operator receives access to users' locally handled page, tab or settings information through Window Dimmer.

## 8. Changes to this policy

If the extension's data practices change, this policy will be updated before or alongside the relevant release, with a revised effective date.

## 9. Contact

For questions about this policy or Window Dimmer's privacy practices, contact [mintrese@proton.me](mailto:mintrese@proton.me).

---

*Window Dimmer · Privacy Policy · Proretard*

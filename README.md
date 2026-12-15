# Privacy Policy — CueTwine (dual subtitles and translation for Netflix + Prime Video)

**Last updated: 2026-12-15** · applies to version 3.10 and later; the 2.0.x release that came before it is covered in section 8 (formerly "Subtitle Translator" / "Netflix Subtitle Tools" / "Netflix Local Bilingual Subtitles")

## 1. Overview
CueTwine ("the Extension") shows and translates subtitles on the Netflix and Amazon Prime Video web players. It is also available as a userscript with the same features. We do not operate any server: everything described below happens in the user's own browser, or directly between the user's browser and a translation service the user chose.

## 2. Information We Collect
The Extension **does not collect any personally identifiable information** and sends nothing to its developer. It never reads or transmits account credentials, passwords, payment details, browsing history, cookies, or watch history.

The following data is stored **only on the user's device**:

- **Preferences**: interface language, target language, translation engine, subtitle style (size, color, position, and similar), keyboard shortcuts, whether translation is enabled, which tab of the panel was open last, and a few markers recording that a one-time step (the first-run card, a settings migration) has already happened. Stored in the Extension's own storage (`chrome.storage.local`), which web pages cannot read.
- **AI API key / DeepL API key** (only if the user enters one): stored in the same Extension storage, on this device only. Each key is sent only to the service it belongs to (see section 3) and is never included in exported settings files.
- **Notebook** (only if the user saves lines or words): the saved subtitle line, its translation, the show / episode name, the address and identifier of the video page, and the timestamp in the video (the last two let the Extension jump back to that scene). Stored in the Extension's storage on this device; it leaves the device only when the user exports it as a CSV / Anki file.
- **Translation cache**: subtitle lines and their translations, kept in the browser's IndexedDB for the video site, so a re-watched episode does not need to be translated again. Capped at 50,000 entries.
- **Usage counter** (version 3.10 and later): four values. The date the Extension first ran; a count of episodes watched past the halfway point with the Extension switched on; how many times the invitation described here has been shown; and whether it has been dismissed. No titles, episode identifiers, or subtitle text are kept. The values are used only to decide whether to show one dismissible invitation to review the Extension or report a problem, and they are never transmitted.
- **Update record** (version 3.10 and later): a marker saying that settings left by version 2.0.x have been looked for (set once on every install, the first time Netflix is opened); and, only on installs that were updated from an earlier version, the version number the Extension was updated from. Installs updated from 2.0.x see a one-line note saying that CueTwine is the same extension under a new name; for that note the Extension keeps how many times it has been shown and whether it has been dismissed. None of this is transmitted.

Users can delete all of this at any time by uninstalling the Extension or clearing its data in the browser's settings.

## 3. Services the Extension Contacts
The Extension only sends subtitle text to a service when the user has turned translation on, and only to the service the user picked:

Translation runs ahead of playback. While translation is on, the subtitle text of the episode being watched is sent in batches, starting from the current playback position, so that lines are ready before they are spoken. With the two free engines (Google, Microsoft), the subtitles of the next episode may also be translated in the background once the current episode is finished translating and more than half watched; this can be turned off in the settings ("Pre-translate the next episode").

| Engine the user picks | What is sent | Sent to |
|---|---|---|
| Google (default) | The subtitle text being translated | Google Translate (`translate.googleapis.com`, two public endpoints of the same service used as backups for each other), directly from the browser |
| Microsoft Translator (free) | The subtitle text being translated | Microsoft (`edge.microsoft.com` for a temporary access token, then `api-edge.cognitive.microsofttranslator.com`), directly from the browser |
| DeepL (bring your own key) | The subtitle text being translated, plus the user's own DeepL API key | DeepL (`api-free.deepl.com` or `api.deepl.com`) |
| AI (bring your own key) | The subtitle text being translated (with recent lines as context and optional glossary entries), plus the user's own API key | The provider the user selected: OpenAI, Anthropic, Google Gemini, DeepSeek, OpenRouter, SiliconFlow, Groq, Mistral, Alibaba DashScope (Qwen), Zhipu (GLM), Moonshot (Kimi), a local Ollama server, or a custom OpenAI-compatible address the user enters |
| Native dual subtitles | Nothing | No translation service is used; a second subtitle track is downloaded from the video site's own servers, exactly as the player would |

**Word lookup** (only when the user clicks a word in the subtitles): the clicked word is sent to Google Translate (`translate.googleapis.com`) to show a dictionary entry; if the user then presses "Translate line", that subtitle line is sent too.

Each provider handles the data under its own privacy policy (for example Google: https://policies.google.com/privacy; Microsoft: https://privacy.microsoft.com/privacystatement; DeepL: https://www.deepl.com/privacy). Usernames, emails, account details, watch history, and device information are never sent to any of them.

When translation is off, the Extension makes no requests to any translation service.

The Extension also contains links to its store page, its issue tracker and this policy. They open in a new tab only when the user clicks them, and nothing is attached to them.

## 4. How the Extension Works With Netflix and Prime Video
- It reads the subtitle files the video site already delivers to the browser, in order to display and translate them.
- On Netflix, it adjusts the player's own request so Netflix returns text subtitles (instead of image subtitles) and lists available subtitle languages.
- Local subtitle files (`.srt`, `.vtt`, `.ttml`, `.ass`, `.ssa`) that the user selects or drops onto the player are parsed entirely in the browser.

## 5. Permissions
- **`netflix.com` and `primevideo.com` (required at install)**: to read and display subtitles on the Netflix and Prime Video web players.
- **`translate.googleapis.com` (required at install)**: for the default Google translation engine and optional word lookup.
- **Regional Amazon domains such as `amazon.co.jp` / `amazon.com` (optional)**: not requested at install time. If the user watches Prime Video on a regional Amazon site, they can grant access to that specific site in the popup or settings page; the Extension only injects its player scripts on `/gp/video/` pages and can be revoked at any time.
- **AI provider, Microsoft Translator, and DeepL hosts (optional)**: not requested at install time. The Extension asks for access to a specific service's host only when the user chooses that engine, and the user can revoke it in the Extension's settings page at any time.
- **`storage`**: to keep preferences and saved notebook entries on the user's device.
- **`scripting`**: to register the Prime Video content scripts on regional Amazon sites that the user explicitly enables.
- **`activeTab`**: to detect the active tab's site when the user clicks the toolbar icon, so the popup can control playback on that page or offer one-click activation on an unenabled Amazon Prime Video site.

## 6. Data Sharing & Sale
We **do not sell, trade, or share** any user data. The Extension contains no advertising, no trackers, and no analytics.

## 7. Children's Privacy
The Extension is not directed at children under 13 and does not knowingly collect information from any user.

## 8. Version 2.0.x
Version 2.0.x ("Netflix Local Bilingual Subtitles", the store release before 3.10) works on Netflix only. It keeps the target language, the interface language and the subtitle style in the browser's storage for `netflix.com` on the user's device, and when translation is on it sends the subtitle text being translated to Google Translate (`translate.googleapis.com`) directly from the browser. It contacts no other service and stores nothing else. Sections 2, 6 and 7 apply to it as written. After the update to 3.10 those settings are carried over on the device (see "Update record" in section 2).

## 9. Changes to This Policy
Material changes will be made by updating this file in the GitHub repository and noted in the release notes.

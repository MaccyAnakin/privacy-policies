# Pulse164 Privacy Policy

**Version 1.0 · Effective 31 December 2026 · Applies to the Pulse164 Chrome extension v1.0.0 and later**

## The short version

- **Your phone numbers never leave your device.** All cleaning, checking, range work and list comparison happen inside your browser.
- **No internet connections.** Pulse164 makes zero network requests. Its security policy blocks them outright.
- **No accounts, analytics, ads, cookies or trackers.**
- **Nothing is sold or shared.** There is nobody to share it with, and the publisher never receives your data.
- **Only your settings are saved** (theme, default country, cleaning options). You can erase them at any time.

## 1. What Pulse164 does

Pulse164 is a Chrome side-panel tool that converts phone numbers into the international E.164 format (for example `+14155552671`) and checks that they are valid. It also expands and groups number ranges, compares two lists of numbers, and shows reference information such as country, number type, local time and general messaging rules.

## 2. Information Pulse164 handles

| Information | Where it comes from | What happens to it |
|---|---|---|
| Phone numbers and any text around them | You paste them, upload a CSV/TXT file, or right-click selected text and choose "Clean phone numbers with Pulse164" | Processed in the side panel's memory only. Never written to disk by Pulse164 and never transmitted. Removed when you click Clear, use "Erase everything", when auto-clear triggers, or when you close the panel. |
| Name of the website you right-clicked on (hostname only, e.g. `example.com`) | Chrome, when you use the right-click menu | Shown once in a message ("Cleaned your selection from example.com"). Never stored or sent. |
| Your settings | Choices you make in the panel | Saved locally with `chrome.storage.local`: theme, default country, cleaning options, auto-clear choice and whether you have seen the quick-start guide. Contains no phone numbers. |
| Optional reference-data file | A `.json` file you choose to load from your computer | Validated strictly and saved locally in IndexedDB. Contains network names, time zones and country rules, not your numbers. |

## 3. Information Pulse164 never collects

Pulse164 does not collect, store or transmit any of the following:

- personally identifiable information about you
- your browsing history
- page contents (other than text you explicitly select and send to it)
- location, authentication or financial information
- health information, communications or keystrokes
- cookies or device identifiers

It runs no analytics, telemetry, crash-reporting or advertising code, and it loads no remote code.

## 4. No network access

Pulse164 v1.0 contains no code that contacts the internet. Its Content Security Policy sets `connect-src 'none'`, so the browser itself blocks any attempt to fetch data.

The **Privacy & data** panel inside the extension shows a live count of internet requests Pulse164 has made in the current session. It should always read 0. Reference data (numbering plans, original networks, country rules) is bundled inside the extension.

## 5. Permissions and why they are needed

| Permission | Why |
|---|---|
| `sidePanel` | To show Pulse164 in Chrome's side panel next to the page you're working on. |
| `contextMenus` | To add "Clean phone numbers with Pulse164" to the right-click menu when you select text. |
| `storage` | To remember your settings (`storage.local`), and to pass a right-click selection to the panel through temporary in-memory storage (`storage.session`). That temporary copy is wiped as soon as it is read, and always when the browser closes. |

Pulse164 requests no host permissions, injects no scripts into web pages and cannot read pages on its own.

## 6. Clipboard and downloads

Pulse164 writes to your clipboard only when you click a Copy button. It creates files only when you click a Download button, and they go to your browser's normal download location.

Exported cells that begin with `=`, `+`, `-` or `@` are neutralised to protect against spreadsheet formula injection.

## 7. Sharing and sale of data

Pulse164 does not sell, rent, share or transfer any user data to anyone, including the publisher. Data is never used for:

- advertising
- credit-worthiness or lending decisions
- any purpose unrelated to the extension's single purpose of working with phone numbers

The use of information handled by Pulse164 adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements.

## 8. Keeping and deleting data

- **Phone numbers:** kept only while the side panel is open. Click **Clear**, close the panel, or turn on **Auto-clear when idle** (5–60 minutes) in Privacy & data.
- **Everything:** open **🛡️ Privacy & data → Erase everything** to delete the numbers on screen, saved settings and any imported reference file in one step.
- **Uninstalling** Pulse164 removes all of its stored data from Chrome.

## 9. Security

Pulse164 follows Chrome Manifest V3 rules: no remote code, no `eval`, no inline scripts, and a strict Content Security Policy. All text shown on screen is inserted as plain text, never as HTML.

Imported reference files are size-limited and checked field by field. Each one is fingerprinted (SHA-256) so teams can confirm they loaded an approved file.

The optional **Screenshot mode** (👁️) partly hides numbers on screen for safe sharing.

## 10. Children

Pulse164 is a business productivity tool and is not directed at children under 13. It does not knowingly handle personal information from children.

## 11. Changes to this policy

A future version might change how data is handled, for example by adding an optional online update. If so, this policy will be updated before that version is released, the effective date above will change, and the release notes will describe the change. Any such feature will be off by default.

## 12. Contact

Send questions about this policy or Pulse164's data handling to the publisher, using the support contact on Pulse164's Chrome Web Store listing.

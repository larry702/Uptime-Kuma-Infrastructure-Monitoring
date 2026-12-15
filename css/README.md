# Uptime Kuma — Custom Status Page CSS

**Revision:** v05 (public edition)  
**Tested Uptime Kuma version:** 2.5.6

## 1. Purpose

This stylesheet improves the readability of the Uptime Kuma status page and adds status-dependent banner colours. It changes presentation only: monitor configuration, check intervals, notifications and availability calculations remain controlled by Uptime Kuma.

![Operational status page](../images/status_page_operational.png)

## 2. Download

Open [uptime_kuma_status_page_v05.css](uptime_kuma_status_page_v05.css) and select **Raw** to copy or download the complete stylesheet.

## 3. Installation

1. Sign in to Uptime Kuma as an administrator.
2. Open **Status Pages** and select the status page you wish to customise.
3. Click **Edit Status Page** (the wording may vary by version).
4. Select the dark theme for the intended appearance.
5. Locate the **Custom CSS** field in the status page editor.
6. Save a separate copy of any existing custom CSS before replacing it.
7. Paste the complete contents of the downloaded CSS file into the field, without Markdown code fences.
8. Save the status page and refresh the browser.
9. View the page outside editing mode and confirm the displayed status agrees with the monitor results.

No Docker restart, Home Assistant configuration change or modification of Uptime Kuma application files is required.

## 4. What the CSS does

| CSS selector | Purpose |
|---|---|
| `body` | Dark page background |
| `.title-flex` | Larger, bold white page title |
| `.shadow-box` | Contrasting cards, rounded borders and hover effect |
| `.overall-status` | Larger banner text and neutral default left border |
| `.overall-status:has(...)` | Conditional banner colours based on native status elements |
| `[data-testid="description"]` | Larger, brighter description text |
| `.group-title` | Uppercase, green group headings |
| `.item-name` | More prominent monitor names |
| `.heartbeat-canvas` | Taller heartbeat display |
| `[data-testid="footer-text"]` | More readable footer |
| `.refresh-info`, `.word` | Readable secondary text and time labels |
| `.item .badge` | Larger uptime badges |
| `.item:hover` | Subtle monitor row highlight |

## 5. Status-dependent banner colours

| Colour | Meaning | Verification |
|---|---|---|
| Green | All monitors operational | Verified |
| Amber | Partial degradation | Verified |
| Red | All monitors down | Verified |
| Blue | Scheduled maintenance styling | Not tested |
| Grey border | Neutral fallback when no conditional rule matches | Observed during development |

![Partial degradation](../images/status_page_degraded.png)

![All monitors down](../images/status_page_all_down.png)

![Recovered status](../images/status_page_recovered.png)

The screenshots show controlled tests, not actual production outages. Amber indicates partial degradation, not necessarily low severity. The individual heartbeat bar colours are drawn by Uptime Kuma; the stylesheet changes the canvas height, not the individual bar colours.

## 6. Customisation

Colours are defined as hexadecimal values within each rule. Adjust `font-size` for text size, `border-radius` for card corners and `height` in `.heartbeat-canvas` for heartbeat display height. Keep a copy of the tested baseline before editing.

Do not apply an unconditional green background to the overall status banner. This could visually misrepresent a failure.

## 7. Compatibility and verification

The conditional rules require browser support for `:has()` (Firefox 121+, Chromium 105+, Safari 15.4+). Older browsers may ignore those rules, leaving the neutral custom border and native status presentation. The stylesheet depends on Uptime Kuma's internal CSS classes and markup, which may change after an upgrade.

Verify normal operation, partial degradation and recovery using disposable test monitors where practical. An all-DOWN banner test should use an isolated test page rather than disrupting production services. Scheduled maintenance styling remains unverified. Always compare the banner text with individual monitor states.

## 8. Rollback

Open the same status page editor, restore your previous CSS (or clear the Custom CSS field if none existed), save and refresh. Restore your previous theme if you changed it. Monitor settings and history are unaffected by this presentation-only change.

## 9. Revision notes

- v01: Initial custom styling.
- v02: Removed unconditional green banner styling.
- v03: Restored white banner text and neutral border.
- v04: Added status-dependent colours and corrected the success icon selector.
- v05: Consolidated comments and verification notes.
- Public edition: Removed private branding and updated test evidence; no functional CSS changes.

[Return to project README](../README.md)

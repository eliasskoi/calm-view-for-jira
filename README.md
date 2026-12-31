<img src="docs/icon128.png" width="64" height="64" alt="Calm View icon">

# Calm View: Sprint Goal & Full Descriptions for Jira Cloud

**Your sprint goal, always in view.** A small browser extension for Jira Cloud by Northbyte Labs.

The new Jira Cloud board no longer shows the sprint goal. Calm View puts the active sprint's goal and end date back
as a slim bar on board pages, so the whole team sees what the sprint is for. It also stops the work item view from
hiding content: the full description, all child and linked work items and the "more details" fields open as each
work item loads.

![Sprint goal back on the board: without and with Calm View](docs/compare_board_1280x800.png)

**Install:** [Chrome Web Store](https://chromewebstore.google.com/detail/gbdkkjebcpknehjmhkfogcpgiffnkomo?utm_source=github&utm_medium=readme) (free)

## What it does
- Shows the active sprint goal and end date on board pages
- Always shows the full description
- Always shows all child work items and all linked work items
- Always opens the "more details" fields
- You can still collapse a section by hand; Calm View will not re-open it while you stay on that work item
- Every feature can be switched off in the options page
- Does not depend on the Jira UI language: it uses Jira's own element ids, not button texts (tested in English and Finnish Jira)
- Administrators can preset or lock the settings with Chrome enterprise policy

It never edits Jira data. It only clicks Jira's own "show more" style controls that are still collapsed.

| Full description | All child work items |
|---|---|
| ![Full description](docs/compare_story_1280x800.png) | ![Child work items](docs/compare_epic_1280x800.png) |

## Privacy in one paragraph
Calm View collects nothing. It has no analytics, no tracking, no servers and no remote code. Its only permission is
`storage`, for your six on/off choices. The only network request it makes goes to the Jira site you are viewing, to
read the active sprint for the sprint goal bar. Full policy: [PRIVACY.md](PRIVACY.md).

## Guides
- [How to show the sprint goal on a Jira Cloud board (2026)](docs/how-to-show-sprint-goal-on-jira-cloud-board.md)
- [How to always show the full description in Jira Cloud's new work item view (2026)](docs/how-to-always-show-full-description-in-jira-cloud.md)

## Documentation
- [How to use, options, site access and administrator policy](docs/USAGE.md)
- [Support and bug reports](SUPPORT.md)
- [Privacy policy](PRIVACY.md)

## About this repository
This repository holds the public documentation, privacy policy and support channel of Calm View. The extension's
source code is not published here at this time.

Not affiliated with, endorsed or sponsored by Atlassian. Jira is a trademark of Atlassian. Chrome is a trademark of
Google LLC.

# How to show the sprint goal on a Jira Cloud board (2026)

*Last checked: December 2026.*

The new Jira Cloud navigation removed the sprint goal from the top of the active sprint board. Many teams relied on that line to keep the board focused, and Atlassian's feature request for bringing it back ([JRACLOUD-93338](https://jira.atlassian.com/browse/JRACLOUD-93338)) has about 700 votes. It was still in "Gathering Interest" status in December 2026.

This page lists every way we know to see the sprint goal again, starting with the ones that need no install.

## 1. Built into Jira (no install)

**Sprint details on the board.** On the active sprint board, open the sprint details control next to **Complete sprint**. It shows the sprint name, dates and goal. It takes one click, but the goal is not visible while you work on the board.

**Backlog.** In the backlog, the goal appears under the sprint name in the sprint header. This is handy during planning, but it is a different screen from the board.

**Vote and watch.** Voting on [JRACLOUD-93338](https://jira.atlassian.com/browse/JRACLOUD-93338) is the only way to get a native, always-visible goal. Please vote rather than adding "+1" comments.

## 2. Atlassian Marketplace apps (installed by a Jira admin)

These apps work for the whole site once an admin installs them. Check each listing for its current price and data handling.

| App | What it does |
|---|---|
| Sprint Goal Reminder | A page that lists each running sprint's goal, board, dates and days left |
| Sprint Goal Tracker | Shows the goal next to the work items that deliver it |
| Better Goals | Goal tracking for Scrum and Kanban boards |

Use one of these if your team wants goal tracking or reporting, not just a visible line.

## 3. Browser extensions (each user installs, no admin app needed)

Extensions change how the page looks in your own browser. They don't need a Marketplace install, but each person installs one. Several small extensions put the goal back on the board, for example *Jira Sprint Name & Goal Add-On*, *Jira Sprint Goals*, *Jira Sprint Goal Display*, *Sprint Details for JIRA* and *Sprint Goals Board for Jira*. Before you install any extension on a work browser, check its permissions and privacy policy.

**Calm View** (by the author of this page) shows the active sprint's goal and end date as a slim bar on board pages. It also turns off Jira's content folding: it shows full descriptions, all child and linked work items, and the "more details" fields.
- Runs only on `*.atlassian.net` (not Confluence). It reads the active sprint from your own Jira site's API with the login you already have.
- Has no analytics, no tracking, no servers of its own and no remote code. Its only permission is `storage`, for your on/off settings.
- Admins can preset its settings with Chrome enterprise policy.
- [Install from the Chrome Web Store](https://chromewebstore.google.com/detail/gbdkkjebcpknehjmhkfogcpgiffnkomo?utm_source=guide&utm_medium=web&utm_campaign=sprint-goal) · [Privacy policy](../PRIVACY.md) · [Usage](USAGE.md)

![Board before and after: the sprint goal bar](compare_board_1280x800.png)

## Which option should you pick?

| You want | Use |
|---|---|
| To check the goal now and then | The sprint details control (built in) |
| The goal always visible to you, with nothing to install site-wide | A browser extension |
| Goal tracking and reports for the whole team | A Marketplace app (admin installs it) |
| A permanent fix | Vote for JRACLOUD-93338 |

## FAQ

**Did Atlassian remove the sprint goal on purpose?** It disappeared from the board header with the new navigation. As of December 2026 the feature request is still open.

**Is it safe to use an extension on our company Jira?** Check what it can access. A content-only extension that sends no data and requests no extra permissions carries less risk. Many companies manage allowed extensions centrally with Chrome policy.

**Does this work on Jira Data Center?** The options above are for Jira Cloud (`*.atlassian.net`).

---
*Not affiliated with, endorsed or sponsored by Atlassian. Jira is a trademark of Atlassian. Other product names belong to their owners.*

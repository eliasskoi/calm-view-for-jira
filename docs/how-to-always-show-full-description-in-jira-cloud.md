# How to always show the full description in Jira Cloud's new work item view (2026)

*Last checked: December 2026.*

Jira Cloud's work item view folds long content: the description stops after a few lines behind **Show more**, the child work item list shows only the first items, and some detail fields sit behind **More fields**. Atlassian rolled out the new work item view to all Jira Cloud sites between October and December 2026, so many teams now meet this on every ticket. The feature request for an "always show full description" option ([JRACLOUD-100026](https://jira.atlassian.com/browse/JRACLOUD-100026)) has about 500 votes and was unresolved in December 2026.

This page lists the ways we know to get the full content back, starting with the ones that need no install.

## 1. Built into Jira (no install)

**Click Show more.** Each user can expand the description on each work item. Jira does not remember the choice.

**Switch back to the classic view (per user).** While Atlassian still offers it, you can return to the classic view for yourself from the **•••** (More actions) menu on a work item. This is likely temporary.

**Admins: site settings.** Jira admins have seen two switches in 2026: *Jira admin settings → System → General configuration → Options → New work item view*, and a Labs switch, *System → Labs → "New work item layouts for List and Global Search"*, which Atlassian support mentioned in JRACLOUD-100026. Both are tied to the rollout and may disappear.

**Vote and watch.** Voting on [JRACLOUD-100026](https://jira.atlassian.com/browse/JRACLOUD-100026) is the way to get a permanent setting. Please vote rather than adding "+1" comments.

## 2. Userscripts (for people who already use Tampermonkey or Violentmonkey)

Two commenters on JRACLOUD-100026 have posted small userscripts that expand the description (and in one case the child work item table) when a work item loads. They work for one user and need a userscript manager. Read the code before you run it on a work browser.

## 3. Browser extensions (each user installs, no admin app needed)

Extensions change only how the page looks in your own browser. Each person installs one. Before you install any extension on a work browser, check its permissions and privacy policy.

- **Auto Expand for Jira** and **Quiet Jira** expand the description.
- **Calm View** (by the author of this page) keeps the full description, all child work items, all linked work items and the "more details" fields open as each work item loads. You can still collapse a section by hand. It also shows the active sprint goal on board pages.
  - Runs only on `*.atlassian.net`. No analytics, no tracking, no servers of its own, no remote code. Its only permission is `storage`, for your on/off settings.
  - Works in any Jira UI language (it uses Jira's element ids, not button texts).
  - Admins can preset or lock its settings with Chrome enterprise policy.
  - [Install from the Chrome Web Store](https://chromewebstore.google.com/detail/gbdkkjebcpknehjmhkfogcpgiffnkomo?utm_source=guide&utm_medium=web&utm_campaign=full-description) · [Privacy policy](../PRIVACY.md) · [Usage](USAGE.md)

| Full description | All child work items |
|---|---|
| ![Full description](compare_story_1280x800.png) | ![Child work items](compare_epic_1280x800.png) |

## Which option should you pick?

| You want | Use |
|---|---|
| To read one long ticket | Show more (built in) |
| The old behaviour for a while | Classic view from the ••• menu, while it exists |
| Everything open on every ticket, for you | A browser extension or userscript |
| The same default for a whole team | An extension preset by browser policy, or vote for a native setting |
| A permanent fix | Vote for JRACLOUD-100026 |

## FAQ

**Why does Jira fold the description?** The new work item view puts key actions and fields first and folds long content to keep the page short. There is no per-user setting for it as of December 2026.

**Will an extension change our Jira data?** A display-only extension does not edit work items. Calm View only opens Jira's own "show more" style controls that are still collapsed.

**Does this work on Jira Data Center?** No. The options above are for Jira Cloud (`*.atlassian.net`).

---
*Not affiliated with, endorsed or sponsored by Atlassian. Jira is a trademark of Atlassian. Other product names belong to their owners.*

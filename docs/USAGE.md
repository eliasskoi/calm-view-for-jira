# How to use Calm View

Calm View: Sprint Goal & Full Descriptions for Jira Cloud, version 0.2.0.

## Install
1. Open the Calm View page in the Chrome Web Store and click **Add to Chrome**.
   (The link is added to the [README](../README.md) when the extension is published.)
2. Open any Jira Cloud page (`https://yourcompany.atlassian.net/...`). Calm View starts working right away.
   No account, sign-up or configuration is needed.

Calm View also works in Microsoft Edge and other Chromium browsers that can install extensions from the Chrome Web Store.

## What you will see
- **Board pages:** a slim bar at the top of the board shows the active sprint's name, goal and end date.
  It appears on boards whose active sprint has a goal. If the sprint has no goal, or the board has no sprints
  (for example a Kanban board), no bar is shown. The × button hides the bar until the next page load.
- **Work item view:** the full description, all child work items, all linked work items and the "more details"
  fields are opened as the work item loads. If you collapse a section yourself, Calm View leaves it collapsed while you stay on that work item; it opens again the next time the work item loads.
- **Confluence pages** (`/wiki/`) are not touched.

## Options
Right-click the Calm View icon → **Options** (or Extensions → Calm View → Details → Extension options).

![Options page](screenshot_options_1280x800.png)

| Option | Default |
|---|---|
| Always show the full description | on |
| Always show all child work items | on |
| Always show all linked work items | on |
| Always show more details fields | on |
| Hide the Agents panel (experimental) | off |
| Show the active sprint goal on boards | on |

Changes apply right away. If you use browser sync, your choices follow you to your other signed-in browsers.

## Limit Calm View to your own Jira site
Every company's Jira Cloud site is a subdomain of `atlassian.net`, so Chrome shows that the extension can
"read and change your data on sites in atlassian.net". To allow only your own site:

1. Open `chrome://extensions` and click **Details** under Calm View.
2. Under **Site access**, choose **On specific sites**.
3. Add `https://yourcompany.atlassian.net`.

## For administrators (managed browsers)
All settings can be preset or locked with Chrome policy (the `3rdparty` extension policy). Locked settings are
greyed out on the options page. Replace `<EXTENSION-ID>` with the id shown in the extension's Chrome Web Store
address.

```json
{
  "3rdparty": { "extensions": { "<EXTENSION-ID>": {
    "expandDescription": true, "expandChildItems": true, "expandLinkedItems": true, "expandDetails": true,
    "hideAgentsPanel": false, "sprintGoalBanner": true,
    "extraExpandLabels": [], "hideSelectors": []
  } } }
}
```

- `extraExpandLabels`: extra button labels to click if Jira renames a "show more" button (up to 30, each up to
  200 characters). Labels containing words such as edit, delete, move, assign, close or resolve are never clicked.
- `hideSelectors`: plain CSS selectors to hide when Jira changes its layout. Anything containing `{ } ; < > @ \` is ignored.
- The extension requests no host permissions beyond its content script match and makes no requests outside the Jira site.

## Troubleshooting
| Problem | What to check |
|---|---|
| No sprint goal bar | The board must have an active sprint with a goal. Reload the board page. Check that the option is on. |
| A section does not open | Jira may have changed its page. Please report it (see [SUPPORT](../SUPPORT.md)) with the section name and your Jira language. |
| Something opens that you do not want | Switch that option off, or collapse the section by hand; Calm View respects it. |

## Uninstall
`chrome://extensions` → Calm View → **Remove**. Your option choices are removed with it.

Not affiliated with, endorsed or sponsored by Atlassian. Jira is a trademark of Atlassian.

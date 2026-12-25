# Privacy policy: Calm View: Sprint Goal & Full Descriptions for Jira Cloud

Publisher: Northbyte Labs. Effective: 25 December 2026. Contact: eliaskoivuluoma@gmail.com.

**Short version: Calm View collects nothing. No data leaves your browser except one request to your own Jira site.**

## What the extension does with data
- It runs only on pages of `https://*.atlassian.net/` (not on Confluence `/wiki/` pages).
- It clicks Jira's own "show more" style controls (full description, all child work items, all linked work items, more
  details fields) in your browser, and can hide the Agents panel with CSS. It does not change any Jira data.
- On board pages it reads the active sprint's name, goal and end date from your Jira site's own REST API
  (`/rest/agile/1.0/board/<id>/sprint?state=active`), using the login you already have, and shows it on the page.
  This request goes only to the Jira site you are viewing. The result is not stored.

## What is stored
- Your option choices (six on/off switches, for example "show full description: on") in Chrome's extension storage
  (`chrome.storage.sync`). Nothing else is written there: no Jira content, no URLs, no site names, no identifiers.
- **Chrome sync:** if you are signed in to Chrome (or Edge) with sync turned on, the browser syncs these six on/off values
  to your other signed-in browsers, the same way it syncs any extension's settings. This sync is done by the browser and
  your Google (or Microsoft) account under that provider's privacy terms; Northbyte Labs receives nothing and cannot
  read it. With sync off, the values stay only in the browser on this device. Removing the extension deletes them.
- Settings your organization's administrator sets by policy (`chrome.storage.managed`) are read, never written.

## What is NOT done
- No analytics, telemetry, tracking, advertising or cookies.
- No servers of ours: the extension makes no requests to Northbyte Labs or any third party.
- Jira content (work items, descriptions, comments, names) is never stored, sold, transferred or used for any purpose
  other than displaying it to you on the page.
- No remote code: all code ships inside the extension package.

## Permissions
- `storage`: to remember your six option choices.
- Site access `https://*.atlassian.net/*` except `/wiki/*` (content script, no separate host permission): needed to
  work on Jira Cloud pages. Chrome shows this as "Read and change your data on sites in atlassian.net". You can limit
  it to your own company's site in Chrome: Extensions → Calm View → Details → Site access → "On specific sites".

## Chrome Web Store limited-use statement
The use of information received from Jira pages adheres to the Chrome Web Store User Data Policy, including the
Limited Use requirements.

## Changes
Changes to this policy are published with the extension's release notes. Questions: eliaskoivuluoma@gmail.com.

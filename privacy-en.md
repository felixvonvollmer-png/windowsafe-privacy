---
title: WindowSafe Privacy Policy
lang: en
---

# WindowSafe Privacy Policy

[Deutsche Fassung](privacy-de.html)


Version 0.1.1 · Last updated: November 29, 2026

WindowSafe is a Firefox add-on that keeps a local safety copy of your normal windows and tabs, so you can reopen a window that was lost. This page explains in plain words what it stores and what it does not.

**In short:** WindowSafe works only on your computer. It has no servers, no accounts, no tracking and no analytics, and the add-on itself sends nothing anywhere.

## What WindowSafe stores

For your normal Firefox windows it stores:

- the addresses (URLs) and titles of your open tabs, and their order
- tab groups, and whether a tab is pinned or muted
- the container of a tab (if you use Firefox containers)
- window size and position
- the window name and the window group you assign in WindowSafe

## Where it is stored

- **In your Firefox profile**, in the add-on's own storage (an IndexedDB database), plus short-lived session markers.
- **As files**: a daily backup in your Firefox download folder (subfolder `WindowSafe`), and exports that you create yourself in a place you choose.

These stored data and files are **not encrypted**. They contain tab addresses and titles, which can be sensitive (for example, addresses of internal or personal pages). Keep the files where you keep other personal files.

## What WindowSafe never stores

- private windows (the add-on is not allowed to run in them)
- page contents
- passwords
- cookies (see the permission note below)
- browsing history
- anything you type into web pages

## No transmission

WindowSafe does not send your data anywhere. The add-on contains no network requests, loads no remote code and declares "no data collection" in its manifest. Import only reads a file you choose and never replaces or deletes existing data.

## Permissions and why they are needed

- `tabs`: read windows and tabs (address, title, order, pinned state) to save and reopen them.
- `tabGroups`: save and restore tab groups.
- `sessions`: mark windows with Firefox's own markers so a window is recognised again after a restart.
- `storage`, `unlimitedStorage`: keep the local record; large profiles need more than the default quota.
- `alarms`: schedule the daily backup and retries without keeping the add-on running.
- `downloads`: write the daily backup and your exports as files, and manage only WindowSafe's own backup files.
- `contextualIdentities`: read your container list so a window is reopened in the right container.
- `cookies`: Firefox gives the container of a tab only with this permission. WindowSafe uses it for that purpose only and never reads, stores or changes cookies.

WindowSafe asks for no access to websites.

## Deleting your data

- **Removing the add-on** deletes the add-on's storage in your profile.
- **Backup files** in the download folder (`WindowSafe` subfolder) and **exports** are ordinary files. They are not deleted when you remove the add-on; delete them yourself.

## External links (only when you click)

WindowSafe contains two links. Nothing is contacted unless you click them.

- **Feedback**: opens a Google Form. What you type there goes to the developer and is handled by Google; Google's privacy policy applies. The form does not ask for an e-mail address; please do not enter personal data or anything you do not want to share.
- **Donate**: opens PayPal. PayPal's privacy policy applies; WindowSafe receives no payment data.

## Children

WindowSafe is a general utility and is not aimed at children. It collects no personal data from anyone.

## Changes

If this policy changes, the new version will be published with the add-on and the date above will be updated.

## Contact

For questions, bug reports and ideas, please use the feedback form: https://forms.gle/yt7xFvQc5UJGzPXV7

The form does not ask for an e-mail address or any other personal data. Please do not enter any.

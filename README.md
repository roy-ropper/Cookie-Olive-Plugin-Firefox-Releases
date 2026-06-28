<img src="icon.png" width="64" height="64" alt="Cookie Olive icon" align="left" />

# Cookie Olive

A Firefox extension for local cookie management (view/edit/import/export/delete) and a global
User-Agent header override, with a sidebar for quick access alongside a full management page.

This repository hosts the **signed, ready-to-install build only**. Source code is not published
here.

## Install

1. Download the latest `.xpi` from [Releases](../../releases).
2. Open Firefox and go to `about:addons`.
3. Click the gear icon → **Install Add-on From File…** → select the downloaded `.xpi`.
4. Click the toolbar icon to open the sidebar.

The `.xpi` in this repo is signed by Mozilla (AMO), so it installs and persists normally on
standard Firefox Release — no developer flags or special channel required.

## What it does

- **Sidebar**: per-domain, collapsible cookie list for the active tab — view, edit, delete, plus
  Export/Import/Delete All for the current domain.
- **Manage page**: the same editing capability as a full table, scoped to a chosen cookie store.
- **User-Agent override**: one global override applied to every request, with a Verify button to
  confirm it's actually being sent.
- **Zero network egress**: no telemetry, no remote config, no analytics — the only network traffic
  is your own browsing, with the User-Agent header rewritten if you've set an override.

## Authorized use only

This tool is intended for use on systems and accounts you are explicitly authorized to test or
manage. It is not designed for, and must not be used for, unauthorized access or any activity
outside the scope of permission you've been granted.

## Permissions

The extension requests `cookies`, `storage`, `webRequest`/`webRequestBlocking`, `activeTab`,
`tabs`, and `<all_urls>` (the last one is required at install time so cookie access and the
User-Agent override work on every site without a per-site approval step).

---
title: MikeVas Keeper Privacy Policy
---

# MikeVas Keeper Privacy Policy

**Effective date: September 25, 2026**

MikeVas Keeper is a local-first browser extension that retrieves login credentials through a locally installed MikeVas Keeper service and Keeper Commander.

## Data handled by the extension

To provide user-requested credential autofill, the extension handles:

- the URL and hostname of the active browser tab;
- Keeper record identifiers and non-secret record metadata;
- usernames and passwords retrieved for the selected Keeper record.

This information is used only to identify the appropriate Keeper record and fill the active page after an explicit user action. The extension does not automatically submit login forms.

## Storage and retention

Usernames and passwords are not stored in browser extension storage, project files, diagnostic logs, GitHub, or the clipboard. Retrieved credentials are held temporarily in the local service's memory and are cleared on expiry, logout, authentication failure, service stop, explicit cache clearing, or record reset.

The extension may store non-secret preferences, normalized website metadata, Keeper record identifiers, counters, and timestamps on the user's device. URL query strings and fragments are removed before website metadata is stored. Users can clear this information by using the extension controls, removing the extension, or deleting the local application data.

## Network communication

The extension communicates with the locally installed MikeVas Keeper service through the browser's native messaging interface. The local service communicates with Keeper services for authentication and vault operations. The developer does not operate an additional server that receives credentials or browsing information.

## Data sharing and sale

MikeVas Keeper does not sell user data. It does not use or transfer user data for advertising, creditworthiness, lending, or purposes unrelated to credential autofill. Information is not shared with the developer. Authentication and vault requests are sent only to Keeper services as required to provide the functionality requested by the user.

## Diagnostics

Diagnostic logs contain operation names, results, timing information, and safe error categories. They are designed not to contain passwords, MFA codes, usernames, full URLs with query data, or vault field values.

## User control

Users can log out, clear the in-memory credential cache, forget preferred records, stop the local service, uninstall the extension, and remove the local MikeVas Keeper application data.

## Limited Use

The use of information received from browser APIs complies with the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Changes

Material changes to this policy will be published on this page with a revised effective date.

## Contact

Privacy or support questions can be submitted through the publisher contact information shown in the browser extension store listing.

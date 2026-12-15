---
title: MikeVas Keeper Privacy Policy
---

# MikeVas Keeper Privacy Policy

**Effective date: December 15, 2026**

MikeVas Keeper is a local-first browser add-on. The common MikeVas Connect runtime owns native vault access through Keeper Commander. Keeper's service handles normal account requests; optional organization diagnostics are described separately below.

## Credential handling and storage

User-requested filling uses the active page URL/hostname, selected Keeper record identity and the requested fields. It does not automatically submit login forms. Account login and MFA are handled in the Connect desktop. Connect remembers the email of the last sign-in. Verification codes are never saved. The master password is not saved on Windows; on a Mac the user can choose to keep it for Touch ID, encrypted with a key of that Mac's Secure Enclave and opened only with a fingerprint. It is never sent to a server and can be deleted with Turn off Touch ID. Credentials are held temporarily in a bounded RAM cache and cleared on expiry, logout, authentication failure, service stop or explicit clearing as applicable. Passwords are not saved in browser extension storage, diagnostic events, GitHub or the clipboard by the fill feature.

Non-secret appearance/preferences, preferred record identifiers, normalized site matching metadata, counters and installation/profile identity may be stored locally. Forgetting a preferred record does not delete the vault record. Logout does not sign out websites that already hold their own session. The OS user controls local application data and any exports.

## Connect presence and optional diagnostic delivery

The local Connect native channel receives fixed product/browser states, an opaque profile identifier and the version/build identity loaded by the add-on. A connected native channel is not proof of successful authentication, routing or synchronization. Browser/device labels and fixed connection/build summaries can be included in the configured organization server's device view.

Diagnostic delivery is optional and configured in Connect Settings → Tunnels with **Send diagnostic metadata to the server** and **Save diagnostic delivery**. It uses the configured HTTPS server and the same protected OS-user device token; it is not an advertising or developer analytics service. Fixed event categories, results, timings, build/state metadata and device/browser labels may be delivered. Passwords, MFA codes, vault field values, workspace contents and page response bodies are excluded from this diagnostic schema. Acknowledged Connect event history is retained for four days; pending events remain until acknowledged, within a bounded 16 MiB journal. Server event history is retained for 90 days. Diagnostic uploads require the optional logs:write device-token scope; an existing policy-only token does not gain that permission automatically. Local histories, pending delivery and server retention are separate. Turning delivery off does not erase already delivered history. Review exported diagnostics before sharing; exports or workspace recovery data may contain information beyond fixed delivery events.

Use Activity and Settings → Tunnels to inspect pending/delivered/rejected counters and delivery errors. Delivered is retained local history, not a lifetime total. Do not post tokens, private hosts, unsanitized exports or personal data in public support issues. Public GitHub Help pages generate normal website requests handled by GitHub; no product credentials are added to Help links.

## User control and contact

Users can log out, clear RAM cache, forget preferred records, disable optional delivery, stop Connect and uninstall the add-on. Revoking a Tunnels device token is separate from a Keeper account session. Removing local files does not delete copies already held by another service. Contact the publisher through the extension store listing for privacy/support questions. Material policy changes are published here with a revised effective date.

---
name: testing-bizpilot-trattoria
description: Run BizPilot Android tablet smoke tests against a populated Trattoria La Bella QA database restored into Docker Desktop. Use for native POS pairing, local entitlement and tenant checks, and read-only tablet workflows.
---

# Testing BizPilot Trattoria on Android

Use a Docker Desktop copy of the populated **Trattoria La Bella** QA fixture and the BizPilot development APK on a Pixel Tablet. Keep the source database and the tablet owner's pairing intact.

## Restore and verify the local API

1. Inventory the Windows and WSL Docker engines independently. A container named `bizpilot-db` can exist in both. Run `docker context show` on Windows and in WSL. Use the Docker Desktop context for the test services.
2. Find the approved QA database by querying the business name and its product count. Confirm the expected plan and active subscription in that same database. Require a populated catalog and floor before testing.
3. Export the source with `pg_dump -Fc --no-owner --no-acl`, copy the binary file to the Docker Desktop PostgreSQL container, and restore with `pg_restore --exit-on-error --no-owner --no-acl` into a new QA database. When crossing from WSL, redirect the dump inside WSL to a mounted Windows path. Keep the dump private and verify the name, plan, and product count on the restored copy.
4. Start a local QA API pointing only at the copy and an isolated Redis database. Use a loopback host port different from the developer API. Disable scheduled jobs and external integrations for the clone. Verify the configured database name and `/health` before opening the emulator. Both database and Redis must be healthy.

## Pair and sign in

1. Discover and qualify the Pixel Tablet serial and the Android Debug Bridge server. Argent can use a different ADB server from the Android SDK default. Use the socket reported by `argent run list-devices`. An emulator booted outside Argent may lack the gRPC token needed by its gestures. Use qualified ADB for observed screen coordinates if the Argent gesture service cannot attach.
2. Preserve an existing pairing by using a fresh Android user or a separate disposable AVD. An inherited device-context 401 against the clone indicates that the old device session is unusable there.
3. Start or reuse Metro for the correct test origin. For a host API on port `8004`, set `EXPO_PUBLIC_API_URL=http://10.0.2.2:8004` before the bundle loads. If the existing Metro is serving another development session, keep it and use a free port for the QA bundle. Open the developer-client deep link with the selected Metro URL and the explicit `com.bizpilot.pos.dev` package. Confirm the foreground app, awake screen, and loaded API origin before entering any credentials.
4. Dismiss Expo's first-run menu and LogBox overlay. Pair through the app with an authorized QA manager from the copy. Keep credentials in the gitignored secrets file used by the **Argent server**, which may differ from the caller's working directory. Use placeholders in UI calls. If a synthetic email is needed, use a format accepted by the API, such as an address under `example.com`. Verify password focus after the keyboard moves the form. Pairing is complete when the local device-context endpoint responds successfully and the terminal belongs to the intended business.
5. Clock in through the tablet if required and sign in with the test PIN. Use the visible keypad and tap **Submit PIN** if the app presents it. Confirm the workspace, role, and authenticated local API activity before navigating.

## Collect workflow evidence

Choose read-only actions that exercise populated screens, such as opening **Manage → Products** and **Manage → Staff**. Capture the displayed counts. Reconcile `GET /products` and `GET /business/users` with non-deleted products and active business memberships in the local database. Record whether a result came from the tablet's local cache or from a request. A successful login or a healthy API alone does not establish that a screen worked.

For the web subscription regression, use a signed-in Business browser session to open Team and verify that Locations shows the Enterprise gate with the correct Business label. Exercise failed checks and Retry in local or staging tests. A native tablet smoke test checks its own access workflow.

Publish operational steps and sanitized outcomes only. Keep credentials, local dumps, staff identities, terminal IDs, and screenshots containing business records out of public Git.

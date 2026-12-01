# Privacy and diagnostics

T3 Code Safe keeps server and desktop diagnostic traces on the machine that produced them.
The build omits product analytics, crash uploads, OpenTelemetry export, build statistics
uploads, and provider feedback uploads. The Agent feedback feature stores reports locally.

## Agent activity for mobile notifications

With **Publish agent activity** enabled, the host sends project and thread titles, model
names, activity status, and environment and thread identifiers to the T3 Connect relay
to deliver mobile notifications and live activities. You can control publishing under
**Settings > Sharing & access** on the host. See [Mobile notifications](./mobile-notifications.md).

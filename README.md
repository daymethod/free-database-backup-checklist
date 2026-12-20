# Free Database Backup Checklist — 8 Checks Before You Trust It

A backup never restored is a hope. Before you trust a free database backup, run these eight checks:

1. **Automatic schedule + timezone** — does it run when you think it does?
2. **Retention days + copies** — how far back can you go, and how many copies exist?
3. **Point-in-time recovery window** — can you restore to a minute, or only to a daily snapshot?
4. **Restore test** — actually try restoring to a copy, never first to production.
5. **Export format you can move** — a standard dump you could import elsewhere.
6. **Storage size + egress fees** — what will storing and downloading it cost?
7. **Encryption + who can access** — know who on the account can download your data.
8. **Failure alerts, not silence** — a failed backup should notify you.

Keep an export outside the provider as well, so losing the account does not mean losing the only copy.

More free-resource checklists from Day Method: https://t.me/day_method

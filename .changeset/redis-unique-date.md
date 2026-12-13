---
"@agendajs/redis-backend": patch
"@agendajs/testing": patch
---

Match `Date` values in `unique()` on Redis, for example `unique({ nextRunAt: date })`. Before, the date was compared in a different format than the stored one, so the job was never found and each save created another one. The `@agendajs/testing` agenda suite checks this behavior.

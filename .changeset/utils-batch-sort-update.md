---
'@directus/api': patch
---

Batched `UtilsService.sort` null-backfill and duplicate-reset updates into chunked `CASE WHEN` queries inside a transaction

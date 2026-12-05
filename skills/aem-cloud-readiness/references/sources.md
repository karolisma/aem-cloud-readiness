# Sources checked

What each Adobe source looked like at the last monthly check. The next check compares against these values and changes the rules only if something moved.

**Last check:** 5 December 2026

| Source | URL | Seen at last check |
| --- | --- | --- |
| Deprecated and Removed Features (AEM as a Cloud Service) | https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/release-notes/deprecated-removed-features | Last update 2026-12-01, page commit `7ece26338d9151913edc8e7175283f0c3477c226` |
| Current Release Notes (AEM as a Cloud Service) | https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/release-notes/release-notes/release-notes-current | Last update 2026-11-27, page commit `448b43b3c2830f78629ca7b6806d117f653ee123`. Current feature release 2026.11.0 (19 November 2026); next, 2026.12.0, planned for 10 December 2026 |
| Adobe Skills repository, `main` | https://github.com/adobe/skills | Commit `6b0118f40f443570e3614e370228b1b2a08a6294` (2026-12-05) |
| `aem-cloud-service` plugin | https://github.com/adobe/skills/tree/main/plugins/aem/cloud-service | Version 1.6.0 |
| `code-assessment` skill | https://github.com/adobe/skills/tree/main/plugins/aem/cloud-service/skills/code-assessment | Version 1.2.0 (2026-12-04) |
| `migration` skill | https://github.com/adobe/skills/tree/main/plugins/aem/cloud-service/skills/migration | Version 1.5.0 (2026-12-04) |

The page dates and commits come from the `last-update` and `git-commit` meta tags in each page's HTML.

## Deprecated-API timeline, as published

From the Deprecated and Removed Features page. It matches the "Deprecated-API deadline" table in `rules.md`.

| When | What Adobe says happens |
| --- | --- |
| Starting November 2026 | Actions Center notification emails |
| December 2026 | Pipelines using the affected APIs pause |
| January 2027 | Those pipelines fail |
| 31 March 2027 | Libraries removed for the first batch |
| 31 December 2027 | Second batch, most entries marked tentative |

## `code-assessment` patterns

Folders with a pattern guide in the skill at the commit above:

`admin-resource-resolver`, `asset-manager`, `event-migration`, `inject-in-sling-model`, `outbound-call-timeouts`, `outdated-dependencies`, `remove-deprecated-api`, `replication`, `request-controlled-security-bypass`, `resource-change-listener`, `scheduler`, `tuning-oak-query-indexes`, `unbounded-query`

Added since version 1.0.1, the version this project's README compares against: `request-controlled-security-bypass` (1.1.0, 16 November 2026) and `admin-resource-resolver` (1.2.0, 4 December 2026).

## `migration` skill pattern ids

As listed in the skill's `SKILL.md` at the commit above: `scheduler`, `resourceChangeListener`, `replication`, `eventListener`, `eventHandler`, `assetApi`, `admin-resource-resolver`, `htlLint`, `lui`, `cdw`, `inputStream`, plus `guavaCache`, `oakIndex` (beta), `osgiConfig`, `dispatcherConversion`, `vault-package-dependencies` and template modernization.

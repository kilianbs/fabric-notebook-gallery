# Fabric Notebook Gallery

Microsoft Fabric notebooks I built to solve real platform tasks. Each one lives in its own folder.

| Notebook | What it does | Changes anything? |
|---|---|---|
| [Runtime 2.0 readiness scan](runtime-2.0-readiness-scan/NB_Runtime20_Readiness_Scan.ipynb) | Scans a workspace and reports what must change before moving Spark workloads from Runtime 1.3 to 2.0 | No. It can optionally write a report table |
| [SQL endpoint metadata sync upgrade](sql-endpoint-metadata-sync-upgrade/NB_SqlEndpoint_MetadataSync_Upgrade.ipynb) | Finds SQL analytics endpoints on the legacy metadata sync (V1) and upgrades them to V2 | Only with `MODE = "upgrade"` |

## Quick start

1. Download the `.ipynb` file.
2. In your Fabric workspace, select **Import** > **Notebook** and upload it.
3. Review the parameters cell.
4. Select **Run all**.

## Runtime 2.0 readiness scan

Checks the workspace settings, environments, notebooks, Spark job definitions and lakehouse Delta tables. Every finding is rated `BLOCKER`, `WARNING` or `INFO`, and the result is shown as tables and an HTML report.

| Parameter | Default | Meaning |
|---|---|---|
| `workspace_id` | `""` | Workspace to scan. Empty means the current one |
| `scan_delta_tables` | `True` | Run `DESCRIBE DETAIL` on every Delta table |
| `output_table` | `""` | Table to overwrite with the findings (needs a default lakehouse). Empty means display only |

Run it with an identity that can read every item in the workspace. A `READY` result does not replace regression testing.

Based on the [Runtime 1.3 to 2.0 migration guide](https://learn.microsoft.com/fabric/data-engineering/runtime-2-0-migration-guide).

## SQL endpoint metadata sync upgrade

| `MODE` | Behavior |
|---|---|
| `"list"` (default) | Read-only. Lists every lakehouse with its sync version |
| `"preflight"` | Also reports the tables that block the upgrade. Converts nothing |
| `"upgrade"` | Also upgrades the V1 endpoints. Endpoints with blockers are skipped unless `UPGRADE_WITH_BLOCKERS = True` |

| Parameter | Default | Meaning |
|---|---|---|
| `WORKSPACE_NAMES` | `[]` | Workspaces to scan. Empty means the current one, `"all"` means every one you can access |
| `LAKEHOUSE_NAMES` | `[]` | Restrict to these lakehouses. Empty means all |
| `LRO_TIMEOUT_SECONDS` | `1800` | Maximum wait for each upgrade operation |

The upgrade modifies the endpoint tables: plan it as a maintenance activity. See the [new metadata sync docs](https://learn.microsoft.com/en-us/fabric/data-engineering/sql-analytics-endpoint-metadata-sync#new-metadata-sync).

## Disclaimer

Personal project, not an official Microsoft product. Test in a non-production workspace first.

## License

[MIT](LICENSE)

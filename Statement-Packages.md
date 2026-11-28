A statement package is a name that groups SQL statements. The rule selects packages, the
[configuration file](Configuration-File) assigns statements to packages. A statement runs if **at least one** of
its packages is selected in the rule.

This way one configuration serves different monitoring depths: a lightweight availability check for test
databases, full monitoring with performance counters for production.

## Packages in the rule
| Rule field | Packages | Note |
| ------ | ------ | ------ |
| Default Statement Packages | `basic`, `standard`, `performance`, `custom_a`, `custom_b`, `custom_c` | All backends. `custom_a/b/c` are empty in the default configuration, for your own statements |
| Oracle Specific Statement Packages | `oracle_pdb`, `oracle_rac_inst`, `oracle_rac_db` | Oracle only, see [Oracle](Oracle#oracle-specific-statement-packages) |
| Custom Statement Packages | any name | Free text, e.g. `examples` (the shipped custom SQL examples) or `custom_multiline`; must match a name in `packages` of your statements |

Which statements the default configuration puts into which package: [Services-and-Thresholds](Services-and-Thresholds).

## Assign statements to packages
In `agent_db.yml` every statement has a `packages` list. Default and own package names can be mixed:

```yaml
cmk_mssql:
  statement_desc:
    mssql_databases:
      packages: [basic, standard]

    mssql_patch_role_order:          # own statement, own package
      separator: sep(0)
      check_header: custom_sql
      item: Role Order
      type: number
      packages: [mssql_clusternode]
```

Select `mssql_clusternode` under *Custom Statement Packages* in the rule of the cluster nodes, and only those
hosts run the statement.

## Tips
- Keep the default packages for the shipped statements and put your own statements into `custom_a/b/c` or own
  names. Then you only have to compare your own lines after an update.
- One statement can be in several packages; it still runs only once per database.
- `packages` must be a YAML list. `packages: basic` (a string) or a list item without a space (`-basic`)
  is not a valid list.

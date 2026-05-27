A statement package is used to summarize statements in [gent_db.yml](https://github.com/automation-monitoring/agent_db/blob/main/etc/agent_db.yml) that are to be executed on the database server. The order of the packages in the ruleset is consistent and as follows:

### Default Statement Packages
<img width="254" height="166" alt="image" src="https://github.com/user-attachments/assets/cdc5afbc-1641-4321-b7cf-0a5134f9d33c" />

###  Specific Statement Packages
<img width="290" height="99" alt="image" src="https://github.com/user-attachments/assets/ad5b0ead-20ef-4b72-9fa9-21f18083df49" />

###  Custom Statement Packages
<img width="484" height="138" alt="image" src="https://github.com/user-attachments/assets/861cd2a1-3f09-4dce-adae-50ba11678101" />

### Assignment of Statements Packages
This is done in the agent_db.yml file. Under the key packages , agent_db expects a list of packages to determine which
statements should be executed in the context of a package. This can be either a default package or a custom package. Mixing
them is not a problem.

```yaml
mssql_databases:
  separator: sep(0)
  check_header: custom_sql
  item: Count Databases
  timeout_sec: 2
  type: number
  unit: DBs
  packages: [basic, standard]

mssql_patch_role_order:
  separator: sep(0)
  check_header: custom_sql
  item: Role Order
  timeout_sec: 2
  type: number
  metric: patch_role_order
  unit: Order
  packages: [mssql_clusternode]
```
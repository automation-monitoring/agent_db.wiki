Custom host attributes let you keep **one** agent_db rule for many database hosts and set only the
values that differ (connection string, port, ...) directly on the host or folder.

> 💡 Since agent_db **1.1.2**. Older versions read the attribute through the Checkmk REST API and fail
> on sites created with Checkmk 2.4 or newer (`401 Client Error: UNAUTHORIZED`).

## 1. Create the custom host attribute
`Setup > Hosts > Custom host attributes > Add attribute`

| Field | Value |
| ------ | ------ |
| Name | e.g. `db_cstr` or `db_port`; used later in the rule as `<<db_cstr>>` |
| Title | any, shown in the host properties |
| Data type | `Simple Text` |
| Add to monitoring configuration | ✅ **must be enabled** |

![Custom host attribute with "Add to monitoring configuration" enabled](images/custom-host-attribute-macro.png)

⚠️ **Add to monitoring configuration** - *Make this custom attribute available to check commands,
notifications and the status GUI* must be checked. Only then Checkmk hands the value over to the special agent.
Without it, the agent can't resolve the attribute (see [Troubleshooting](#troubleshooting)).

The switch can also be enabled later on an existing attribute; afterwards activate the changes.

## 2. Set the value on the host or folder
Open the host (or a folder, the value is inherited like every host attribute) and set the attribute in the
topic `Custom attributes`, for example:

| Attribute | Value | Meaning |
| ------ | ------ | ------ |
| `db_cstr` | `XEPDB1;PDB2` | two databases / PDBs, separated by `;` |
| `db_port` | `1522` | listener port of this host |

## 3. Use the attribute in the rule
In the `Database Special Agent` rule (search for it in the Setup menu) enter `<<name_of_the_attribute>>` instead of a fixed value:

| Rule field | Example |
| ------ | ------ |
| Connection String | `<<db_cstr>>` (see [Rule-Reference](Rule-Reference#connection-string)) |
| TCP Port (in `Database Backend`) | `<<db_port>>` |
| Instance (in `Database Backend`) | `<<db_instance>>` |
| User | `<<db_user>>` |

Rules:
- The whole field must be the placeholder: `<<db_cstr>>` works, `PDB_<<db_cstr>>` does not.
- For the connection string only the first entry is evaluated. Put several databases into the attribute,
  separated by `;`, not into several rule entries.
- Passwords can't be taken from custom host attributes; use the password field or the password store.

Activate the changes. The attribute values are resolved when Checkmk builds the special agent command, so
changing a value always needs an activation.

## Troubleshooting
Run the agent for one host as site user:

```bash
cmk -d <hostname>
```

```
🔴 [special_db]: Agent exited with code 1: Custom host attribute 'db_cstr' is not available as host macro for <hostname>. ... (REST API fallback not possible: no automation.secret)
```
<details>
  <summary>💡 Fix</summary>

- Enable **Add to monitoring configuration** on the custom host attribute (step 1).
- Check that the attribute has a value on the host (or its folder).
- Check the spelling: the name in `<<...>>` must match the attribute name.
- Activate the changes.
</details>

```
🔴 [special_db]: Agent exited with code 1: Custom host attribute 'db_cstr' is not available as host macro for <hostname>. ... (REST API fallback failed: HTTP 401 UNAUTHORIZED; automation secret outdated?)
```
<details>
  <summary>💡 Fix</summary>

Same as above. On sites upgraded from older Checkmk versions the agent falls back to the REST API with the
`automation` user; this fails if its secret was changed. Enabling the switch avoids the REST API completely.
</details>

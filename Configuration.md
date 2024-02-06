Inspecta can be configured either through an .env file or environment variables, depending on your usage. The variable names remain consistent for both methods. It is crucial to read this page in its entirety to avoid potential issues.

Below is an example of a comprehensive .env file that includes all available configuration options.

```env
# format: <driver>://<user>:[<password>]@<host>:<port>/[<db>:]<schema> (db is required for drivers that differentiate between db and schema)
# mysql://user:password@localhost:3306/schema
# mariadb://user:password@localhost:3306/schema
# postgresql://user:password@localhost:5432/db:schema
DSN=

# Specify an alternate schema to hold the change tables
ALTERNATE_SCHEMA=

# Set the name of history table used by Inspecta to track changes (default: inspectadb_history)
HISTORY_TABLE=inspectadb_history

# Set prefix of change table (format: <prefix>_<trigger_table>_<suffix>)
CHANGE_TABLE_PREFIX=

# Set suffix of change table (default: audit, format: <prefix>_<trigger_table>_<suffix>)
CHANGE_TABLE_SUFFIX=audit

# Rename change_id column in trigger table (default: change_id)
CHANGE_ID_COLUMN=change_id

# Rename change_action column in trigger table (default: change_action)
CHANGE_ACTION_COLUMN=change_action

# Rename change_id column in trigger table (default: changed_by)
CHANGED_BY_COLUMN=changed_by

# Rename change_id column in trigger table (default: changed_at)
CHANGED_AT_COLUMN=changed_at

# CSV of tables to exclude from CDC
EXCLUDE=

# 'on', 'anonymous', or 'off'
# Learn more: https://github.com/inspectadb/inspectadb/wiki/Telemetry
TELEMETRY=on

# Required license key for usage
# Get your free, personal use, license here: https://inspectadb.org/getting-started
LICENSE_KEY=
```

**Note:** Do not modify the following configuration options after running the `audit` command otherwise you risk breaking your CDC setup:

- `ALTERNATE_SCHEMA`
- `HISTORY_TABLE`
- `CHANGE_ID_COLUMN`
- `CHANGE_ACTION_COLUMN`
- `CHANGED_BY_COLUMN`
- `CHANGED_AT_COLUMN`
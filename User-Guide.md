# User Guide

## Signing in

Open `https://dbv.localhost`, enter your Keycloak username and password, and sign in. dbv refreshes tokens automatically until the Keycloak SSO session expires.

## Sidebar and connection status

- The left sidebar is split into **Databases** and **Collections**
- Click a database to load its collections
- Click a collection to open it in a new tab
- The sidebar is resizable
- A connection strip shows MongoDB status, masked URI, **Reconnect**, and **Change**
- The **Change** dialog lets you switch URI, default database, and optional TLS certificate settings without restarting dbv

## Databases and collections

- `dbv-admin` can create and drop databases and collections
- System databases such as `admin`, `config`, and `local` are protected from deletion
- Dropping a database or collection automatically closes any affected tabs

## Tabs

Each collection opens in its own tab.

- Opening the same collection again creates another tab
- Tabs keep their own filter, sort, projection, pagination, view mode, pipeline, and editor state
- Right-click a tab for **Close Other Tabs** and **Close All Tabs**
- At least one tab always remains open

## Documents

### Query modes

The query bar supports two modes:

| Mode | Description |
|---|---|
| **MQL** | Filter, Sort, and Projection editors with schema-aware Monaco autocomplete |
| **SQL** | A SQL `SELECT` editor translated into MQL with a live preview |

Supported SQL translations include `WHERE`, `AND`, `OR`, `NOT`, `LIKE`, `IN`, `BETWEEN`, `IS NULL`, `ORDER BY`, `SELECT`, and `LIMIT`.

Example:

```sql
SELECT name, age FROM users WHERE status = 'active' ORDER BY age DESC LIMIT 20
```

### Views

You can switch between:

- **Table view**
- **Tree view**
- **JSON view**

BSON values such as dates, ObjectIds, UUIDs, longs, and decimals are rendered in a readable way across the UI.

### Selection and bulk actions

- Select rows with the checkbox column
- Use the header checkbox to select the current page
- The selection bar supports **Export JSON**, **Export BSON**, and **Delete Selected** (`dbv-admin` only)
- **Delete Selected** sends the checked document `_id` values to the bulk delete endpoint
- Selection clears when you change page, switch collection, or finish a bulk delete

## Editing documents

`dbv-admin` users can create, edit, and delete documents.

The editor has two modes:

| Mode | Description |
|---|---|
| **Form** | Type-aware editor generated from the inferred schema |
| **JSON** | Full Monaco editor with BSON Extended JSON support |

Form mode includes dedicated widgets for dates, booleans, numbers, ObjectIds, and JSON textareas for complex values. `_id` stays read-only while editing an existing document.

Examples of BSON Extended JSON:

```json
{ "$oid": "507f1f77bcf86cd799439011" }
{ "$date": "2024-01-01T00:00:00Z" }
{ "$numberLong": "9007199254740993" }
```

## Aggregate, Update, Delete, Schema, and Indexes

- **Aggregate** runs pipelines with Monaco editing, elapsed time, and JSON results
- **Update** runs collection-scoped `updateMany` commands (`dbv-admin` only)
- **Delete** runs collection-scoped `deleteMany` operations with tuple-style `(filter, options)` input (`dbv-admin` only)
- **Schema** samples up to 100 documents and shows field paths, observed types, coverage, and nullability
- **Indexes** lets you view, create, and drop indexes, including TTL and partial filter expressions

Example Delete input:

```js
(
  { "status": "inactive" },
  {
    "hint": "_id_",
    "maxTimeMS": 30000
  }
)
```

The Delete tab uses MongoDB driver's `collection.delete_many(filter, options)` method for the current collection.

## Commands

The **Commands** tab provides a split-panel MongoDB command runner for `dbv-admin`.

- Templates are grouped by server, database, collection, replication, and administration
- The editor can run against the current database or the `admin` database
- Explain templates default to `executionStats`
- The collection command templates include **update** (`multi: true`) and **delete** (`limit: 0`) for the active collection
- The **delete** command template runs a MongoDB `delete` command through `/api/databases/{db}/run_command`

Example command template payload:

```json
{
  "delete": "users",
  "deletes": [
    { "q": { "status": "inactive" }, "limit": 0 }
  ]
}
```

## Import and export

- **Export JSON** downloads matching documents as formatted JSON
- **Export BSON** downloads matching documents in BSON format
- **Import** accepts `.json` and `.bson`
- Import can optionally replace existing collection data

## Roles and permissions

| Action | `dbv-viewer` | `dbv-admin` |
|---|:---:|:---:|
| Browse data | ✅ | ✅ |
| Run aggregate queries | ✅ | ✅ |
| View schema and indexes | ✅ | ✅ |
| Export JSON and BSON | ✅ | ✅ |
| Create, edit, delete documents | ❌ | ✅ |
| Import JSON and BSON | ❌ | ✅ |
| Manage databases and collections | ❌ | ✅ |
| Create and drop indexes | ❌ | ✅ |
| Run commands and updates | ❌ | ✅ |

# User Guide

## Logging in

Navigate to **https://dbv.localhost** and enter your Keycloak credentials. After a successful login a JWT is stored in `sessionStorage` and you are redirected to the main browser page.

## Layout

```
┌──────────────────────────────────────────────────────┐
│ Header: title · language selector · logout           │
├──────────────────────────┬───────────────────────────┤
│ Sidebar                  │ Tab bar                   │
│ ┌────────┬────────────┐  │ ┌───────────────────────┐ │
│ │ DBs    │ Collections│  │ │ Tab content           │ │
│ │        │            │  │ │ (table/tree/…)        │ │
│ └────────┴────────────┘  │ └───────────────────────┘ │
└──────────────────────────┴───────────────────────────┘
```

## Sidebar

- The left sidebar is split into two independently scrolling columns: **Databases** on the left and **Collections** on the right
- **Click a database** to show its collections in the right column
- **Click a collection** to open it in a new tab
- The sidebar is resizable by dragging the divider (default 420 px, up to 700 px)

## Tabs

Each open collection gets a tab. Tabs show the collection name and can be closed with ×. You can have multiple collections open simultaneously.

- **Right-click any tab** to open a context menu with:
  - **Close Other Tabs** — closes all tabs except the one you right-clicked
  - **Close All Tabs** — closes every open tab (a new empty tab is created automatically)

## Viewing documents

Documents are displayed in a **table view** by default. Click the tree-view icon in the toolbar to switch to JSON tree view.

### Query modes

The query bar supports two modes, toggled with the **MQL / SQL** button group:

**MQL mode** (default) — write MongoDB Query Language directly:

| Field | Description |
|---|---|
| Filter | JSON filter expression, e.g. `{"status":"active"}` or `{"age":{"$gt":18}}` |
| Sort | JSON sort expression, e.g. `{"price":-1}` (descending) or `{"name":1}` (ascending) |
| Projection | JSON projection, e.g. `{"name":1,"price":1,"_id":0}` |
| Limit | Maximum number of documents to return |

All fields are powered by Monaco with **schema-aware autocomplete** (field names, BSON types, and operators like `$gt`, `$in`, `$regex`, `$elemMatch` are suggested automatically). Press **Ctrl+Enter** (inside any editor) or **Apply** to run; **Clear** resets all fields.

- While a query is running the **Apply** button shows **Loading...** and is disabled; an ⏳ status label is displayed alongside
- After a successful query the elapsed time is shown (for example `42 ms` or `1.23 s`)
- The Filter, Sort, and Projection editors share a linked **resizable height** - drag the handle below any one of them to resize all three together

**SQL mode** — query with familiar SQL `SELECT` syntax:

- Type a standard SQL `SELECT` statement; it is translated to the equivalent MQL automatically
- A **live MQL preview** is shown below the editor so you can inspect the translation before applying
- Press **Ctrl+Enter** or **Apply** to run
- The SQL editor is **resizable** - drag the handle below it to adjust the editor height independently

Supported SQL → MQL translations:

| SQL clause | MongoDB equivalent |
|---|---|
| `WHERE field = 'val'` | `$eq` |
| `WHERE field != 'val'` | `$ne` |
| `WHERE field > / >= / < / <= val` | `$gt / $gte / $lt / $lte` |
| `AND / OR / NOT` | `$and / $or / $nor` |
| `LIKE '%x%'` | `$regex` |
| `IN (...) / NOT IN (...)` | `$in / $nin` |
| `BETWEEN a AND b` | range filter |
| `IS NULL / IS NOT NULL` | `$eq: null / $ne: null` |
| `ORDER BY field DESC` | sort |
| `SELECT col1, col2` | projection |
| `LIMIT n` | limit |

Example: `SELECT name, age FROM users WHERE status = 'active' ORDER BY age DESC LIMIT 20`

### Pagination

Use the ◀ ▶ buttons at the bottom of the document table; page size is configurable (10 / 20 / 50 / 100).

## Editing documents

- **Edit**: click the pencil icon on a row → edit in the larger document modal → Save
- **Delete**: click the trash icon on a row (single) or use bulk select → Delete Selected
- **Insert**: click **+ New Document** in the toolbar
- The editor modal can grow to **900 px wide** and **90% of the viewport height**, giving more room for nested fields and longer documents
- The JSON editor is taller, and the form editor uses larger inputs and a taller scroll area for easier editing

## Indexes

Click the **Indexes** tab in the toolbar to view existing indexes or create new ones.

- The table shows index name, key fields and directions, unique/sparse flags, TTL, and **partial filter expression** when present
- The create-index dialog supports an optional **Partial Filter Expression** so the index only covers documents matching a MongoDB query document such as `{"status": "active"}`

## Schema

Click the **Schema** tab to see an auto-inferred schema from the first 100 documents.

## Aggregation

Click the **Aggregate** tab to build and run aggregation pipelines.

- Press **Ctrl+Enter** or **Run** to execute
- While running, the **Run** button is disabled and shows ⏳
- After a successful run the elapsed time is displayed
- The pipeline editor is **resizable** - drag the handle below it to adjust the editor height
- Results are shown in a read-only JSON viewer below the editor

## Commands

Use the **Commands** tab to run raw MongoDB commands from a split-panel command palette.

- The collection command group includes **`explain`** (find) and **`explainAggregate`** templates, both defaulting to `"verbosity": "executionStats"`
- The command editor is **resizable** - drag the handle below it to adjust the editor height independently
- Press **Run** or **Ctrl+Enter** to execute; while running, the button is disabled and shows ⏳
- After a successful command the elapsed time is displayed
- Results are shown in a read-only JSON viewer, and errors are highlighted inline

## Import / Export

- **Export**: toolbar → Export → choose JSON or CSV
- **Import**: toolbar → Import → drag & drop or browse for a JSON/CSV file

## Logging out

Click the logout icon in the header. The JWT is cleared and you are returned to the login screen.

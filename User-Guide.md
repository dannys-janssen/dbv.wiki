# User Guide

## Logging in

Navigate to **https://dbv.localhost** and enter your Keycloak credentials. After a successful login a JWT is stored in `sessionStorage` and you are redirected to the main browser page.

## Layout

```
┌─────────────────────────────────────────┐
│  Header: title · language selector · logout │
├──────────────┬──────────────────────────┤
│  Sidebar     │  Tab bar                 │
│  (databases  │  ┌──────────────────┐    │
│   / colls)   │  │ Tab content      │    │
│              │  │ (table/tree/…)   │    │
└──────────────┴──────────────────────────┘
```

## Sidebar

- **Expand a database** to see its collections
- **Click a collection** to open it in a new tab
- The sidebar is resizable by dragging the divider

## Tabs

Each open collection gets a tab. Tabs show the collection name and can be closed with ×. You can have multiple collections open simultaneously.

## Viewing documents

Documents are displayed in a **table view** by default. Click the tree-view icon in the toolbar to switch to JSON tree view.

| Feature | How |
|---|---|
| Filter | Enter a JSON filter in the filter bar (e.g. `{"status":"active"}`) |
| Sort | Click a column header; click again to reverse |
| Projection | Click the columns icon to show/hide fields |
| Pagination | Use the ◀ ▶ buttons; page size is configurable |

## Editing documents

- **Edit**: click the pencil icon on a row → edit JSON in the form editor → Save
- **Delete**: click the trash icon on a row (single) or use bulk select → Delete Selected
- **Insert**: click **+ New Document** in the toolbar

## Indexes

Click the **Indexes** tab in the toolbar to view existing indexes or create new ones (name, keys, unique, sparse, TTL).

## Schema

Click the **Schema** tab to see an auto-inferred schema from the first 100 documents.

## Aggregation

Click the **Aggregate** tab to build and run aggregation pipelines.

## Commands

Use the **Commands** bar (bottom of the page) to run raw MongoDB commands (e.g. `db.runCommand({ping:1})`).

## Import / Export

- **Export**: toolbar → Export → choose JSON or CSV
- **Import**: toolbar → Import → drag & drop or browse for a JSON/CSV file

## Logging out

Click the logout icon in the header. The JWT is cleared and you are returned to the login screen.

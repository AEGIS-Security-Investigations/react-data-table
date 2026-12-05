# React Data Table for React 19

`@brotskyllc/react-data-table` renders controlled React 19 data tables with sorting callbacks, selection, and customizable columns. Your app provides the rows, business logic, and persistence.

<a href="https://www.npmjs.com/package/@brotskyllc/react-data-table">npm package</a> · [License](./LICENSE)

<p>
  <a href="https://www.prlane.com/"><img src="https://www.prlane.com/brand/prlane/prlane-symbol-dark.png" alt="" height="24" align="absmiddle"> Proudly uses PRLane</a>
  &nbsp;·&nbsp;
  <a href="https://www.brotskydesigns.com/"><img src="https://www.brotskydesigns.com/apple-touch-icon.png" alt="" height="24" align="absmiddle"> By Brotsky, LLC</a>
</p>

A controlled React 19 table renderer extracted from AEGIS's shared table. The host owns data fetching, search, filtering, pagination, selection state, preferences, business actions, and exports. No network or storage access is performed by this package.

## Install

```sh
npm install --save-exact @brotskyllc/react-data-table@0.1.1
```

The package is MIT licensed. When redistributing it, preserve `LICENSE` and `THIRD_PARTY_NOTICES.md`. A checksum-verified `npm pack` artifact is also supported.

## Used by

<p>
  <a href="https://www.myguardforce.com/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://www.myguardforce.com/myguardforce-logo-dark.svg"><img src="https://www.myguardforce.com/myguardforce-logo.png" alt="" height="24" align="absmiddle"></picture> MyGuardForce</a>
  &nbsp;·&nbsp;
  <a href="https://www.prlane.com/"><img src="https://www.prlane.com/brand/prlane/prlane-symbol-dark.png" alt="" height="24" align="absmiddle"> PRLane</a>
  &nbsp;·&nbsp;
  <a href="https://www.blabadoo.com/"><img src="https://www.blabadoo.com/brand/icon-192.png" alt="" height="24" align="absmiddle"> Blabadoo</a>
  &nbsp;·&nbsp;
  <a href="https://app.mentionmoth.com/"><img src="https://app.mentionmoth.com/apple-touch-icon.png" alt="" height="24" align="absmiddle"> MentionMoth</a>
  &nbsp;·&nbsp;
  <a href="https://factory.brotskydesigns.com/"><img src="https://factory.brotskydesigns.com/apple-icon" alt="" height="24" align="absmiddle"> Startup Factory</a>
</p>

## Usage

```tsx
'use client';
import { DataTableCore, type TableColumn } from '@brotskyllc/react-data-table';

type Item = { id: string; name: string; count: number };
const columns: TableColumn<Item>[] = [
  { key: 'name', header: 'Name' },
  { key: 'count', header: 'Count', className: 'text-right' },
  { key: 'actions', header: 'Actions', render: (_value, row) => <button onClick={() => console.log(row.id)}>Open</button> },
];
export function Example({ rows }: { rows: Item[] }) {
  return <DataTableCore data={rows} columns={columns} scrollAreaLabel="Items"
    onSort={() => {}} onSelectAll={() => {}} onRowSelect={() => {}} />;
}
```

Use stable unique string `id` values for selection, expansion, dragging, and inline pickers. The index fallback is only suitable for static, non-interactive rows.

## Styling and customization

The package uses Tailwind utilities and semantic tokens (`background`, `foreground`, `muted`, `border`, `ring`, `primary`, `popover`). Include its published source in the host's Tailwind scan. For Tailwind 4, add a path relative to the stylesheet:

```css
@source "../../../node_modules/@brotskyllc/react-data-table/src";
```

For Tailwind 3 include `./node_modules/@brotskyllc/react-data-table/src/**/*.{ts,tsx}` in `content`. Supply your existing light/dark theme and animation utilities.

- `columns`: nested keys, custom cell rendering, widths, alignment, header tooltips, `headerClassName` and cell classes.
- `sort` + `onSort`: controlled indicator and callback. The renderer never rearranges rows. `sortRowsByColumn` is an optional immutable client-sort helper.
- `selection`, `allSelected`, `hasSelectableRows`, `onSelectAll`, `onRowSelect`: host-controlled state and eligibility. The host defines selection scope and keeps off-page selections.
- `expandableRows`: controlled or local expansion with accessible toggle labels and panel IDs.
- `columnResize`: a structural `ColumnResizeApi` adapter. The host owns measurement, bounds, storage and persistence. Controls support pointer dragging, arrows (Shift for larger steps), Home and double-click reset.
- `draggable`: opt-in lazy drag-and-drop body and host `onDragEnd`; requires stable IDs. React Suspense replaces the original Next-specific loader.
- `rowClassName`, row hover/click callbacks, test IDs, `footer`, `emptyState`, `isTableLoading`, and `loadingRowCount` cover presentation customization.
- `useDataTableRowPickerOpen`: preserves inline picker state through row refreshes. Import this hook from the same package as the renderer so context identity stays shared.

### coss UI appearance

Opt in per table with `appearance="coss"`. Omit it (or use `appearance="default"`)
to keep the existing appearance. The coss option adapts the upstream table and
loading skeleton and uses coss-style Base UI checkboxes and tooltips. It keeps
the same controlled sorting, selection, resizing, expansion, drag behavior,
and accessible overflow region.

```tsx
<DataTableCore
  appearance="coss"
  data={rows}
  columns={columns}
  scrollAreaLabel="Items"
  onSort={handleSort}
  onSelectAll={handleSelectAll}
  onRowSelect={handleRowSelect}
/>
```

Keep the Tailwind source scan above. Use your coss theme, including
`input`, `primary-foreground`, and `popover-foreground` alongside the shared
tokens. Table hover and footer shading use CSS theme variables
`--background` and `--card`. For Tailwind 3 hosts, expose these as actual CSS
colors (for example, `hsl(0 0% 100%)`). In both Tailwind versions use the
same dark-mode selector as your app. Cells are compact and do not wrap in the
coss appearance by default; add `whitespace-normal` to a column's
`className` if its content should wrap.

Keep authentication, GraphQL types, application IDs, export auditing, saved views, responsive facet chrome, pagination and retry UI in the host. Business actions remain cell render functions supplied by the app.

## Frequently asked questions

### Does React Data Table fetch or paginate data?

The application owns fetching, filtering, and pagination. Pass the current rows, columns, selection, and callbacks to the table renderer.

## Development and distribution

```sh
npm ci
npm run build
bun test
npm pack --dry-run
npm run check:package
npm run test:consumer
```

TypeScript emits ESM and declarations. React remains a peer dependency; third-party code is installed as dependencies rather than bundled. The client entry preserves `use client`; relative imports use `.js` for native ESM compatibility.

The build clears old output before compiling. The package audit inspects the real tarball, checks its allowlist, export targets, client boundaries and React peers, and scans for credential patterns, private imports and workstation paths. The consumer check installs that tarball into a temporary application, resolves both entries in native ESM, checks declarations with strict TypeScript settings, server-renders synthetic rows, and generates Tailwind 3 styles from the published source. It uses network access to install public dependencies and removes its temporary files on completion. Neither check publishes anything.

The initial adapters should be reviewed before expanding migration to other tables. No registry publish automation is configured. Registry publication requires owner approval, verified npm organization access and a final pack audit. Publish an approved tarball with `npm publish <tarball> --access public --registry=https://registry.npmjs.org/`. Never commit registry credentials.

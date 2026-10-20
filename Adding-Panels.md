# Adding panels

A panel has two parts: a **definition** (identity, sizing, settings, and component) and a **React component** (data states and presentation).

## Where code goes

Create a feature folder under `dashboard/panels/<feature>/`:

- `<Name>Panel.tsx` — render the panel; use shared hooks and UI.
- `index.ts` — export a `definePanel({...})` definition with type, title, category, size, settings, fields, and component.
- `<Name>Panel.styles.ts` — add only if the feature needs custom styles.

Then import the definition in `dashboard/panels/registry/panels.list.ts` and add it to `allPanels`. The registry uses that list for panel lookup and creation.

For metrics, prefer the existing metric configuration and panel factories in `dashboard/panels/metric/` rather than cloning a stat or chart panel.

## Keep in mind

- Give the panel a stable unique `type`; saved layouts refer to it.
- Choose sensible default/minimum sizes and settings. Define settings fields so the existing settings UI can edit them.
- Reuse `useLive`, `useSeries`, or the appropriate shared data hook. Add a backend endpoint only when the existing API cannot provide the data.
- Handle loading, request errors, and unavailable data explicitly; use shared `PanelLoading`, `PanelError`, and `EmptyState` patterns.
- Avoid fetching directly from a component when shared data hooks can deduplicate and poll requests.
- Check permissions before exposing sensitive data; see [Security](Security).

See [Coding guidelines](Coding-Guidelines) for broader project conventions.

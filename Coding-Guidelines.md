# Coding guidelines

Keep changes small, explicit, and consistent with the existing layers. Add flexibility where a real extension point exists; avoid building frameworks for one use.

## Backend

- Controllers handle HTTP input, authorization, and response shape. Put reusable domain behavior in a service; put database access in a focused store.
- The collector coordinates small probes. Add a probe for a distinct source or task instead of growing one large collection routine.
- Type and bound external input at the boundary. Use allow-lists for selectable fields and Laravel query-builder bindings for values.
- Return clear errors; do not hide failures behind empty success-shaped data. Catch exceptions only where the code can handle or report them.

## Dashboard

- Keep panel UI, panel definition, and styling close to the feature that owns them. Reuse shared UI, hooks, formatters, and chart components.
- Keep API calls in `dashboard/api`, shared fetching in `dashboard/data`, and panel presentation in `dashboard/panels`.
- Use the existing typed panel definitions and settings fields rather than panel-specific configuration plumbing.
- Keep components focused; extract a helper when it clarifies a real repeated operation, not just to split lines.

## Before submitting

- Follow neighboring naming, formatting, and localization patterns.
- Preserve existing behavior and avoid unrelated edits.
- Run `npm run typecheck` for dashboard changes. Run `npm run build` where the local environment supports the packaging script.

For a concrete feature layout, see [Adding panels](Adding-Panels); for access-control expectations, see [Security](Security).

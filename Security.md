# Security

MC Panels adds a dashboard and API to Pterodactyl; it does not grant access to the panel, server console, files, or power controls.

## Access control

- Requests use Pterodactyl's authenticated server routes, then MC Panels checks the relevant permission.
- The server owner and Pterodactyl root administrators have full MC Panels access. Other users need Pterodactyl server access and an MC Panels grant.
- Permissions are separate capabilities: dashboard viewing, layout editing, profile management, data access, and IP visibility. A data-management grant includes data viewing.
- Access requests grant nothing until reviewed. Approving one grants dashboard viewing only.

## Sensitive data

- Player IP history is optional, retention-controlled, and visible only to the owner, root administrators, or users with `ips.view`.
- Do not paste unredacted IPs, emails, server identifiers, API tokens, or log contents into public issues.
- External status, bridge, geolocation, and avatar URLs are configurable. Use trusted endpoints and avoid putting secrets in URLs; configured URLs can be visible to panel administrators.

## When changing code

- Keep every query scoped to the route's server ID; never trust a client-supplied server ID as authorization.
- Authorize before returning private data or applying edits. Validate inputs and constrain editable table/column names to explicit allow-lists.
- Use Laravel's query builder bindings for values; do not concatenate user input into SQL.
- Keep diagnostics useful but avoid logging credentials, tokens, or unnecessary personal data.
- Preserve retention and permission checks when adding data surfaces. See [Coding guidelines](Coding-Guidelines) and [Adding panels](Adding-Panels).

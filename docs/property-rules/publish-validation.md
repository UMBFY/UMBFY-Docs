# Publish Validation

Property Rules evaluates conditional behavior in the Backoffice and checks conditional required fields again on the
server when content is published.

## What to expect

- When a condition changes, the affected properties update in the editor without reopening the item.
- If a property is conditionally required, the server checks that requirement during publishing.
- Saving a draft is not blocked by conditional required fields; publish validation is where those requirements are
  enforced.
- Hiding or disabling a property does not clear its value.

## Important limits

Property Rules is not an authorization system. Use Umbraco user permissions to control who can access or edit
content. A rule can restrict editing behavior, but cannot grant permissions that a user does not have.

Rules apply in document and element workspaces, including Block List, Block Grid, nested blocks, block settings,
and culture-specific editing. They do not run inside a block edited inline within a Rich Text Editor. Opening that
block in its own editor applies the rule; the server still checks conditional requirements when publishing.

For rule setup, see [Writing Rules](writing-rules.md).

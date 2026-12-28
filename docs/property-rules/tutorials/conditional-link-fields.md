# Show and require link fields conditionally

This example shows link fields on a card only when an editor enables a link. It follows the `Journey Card` example
documented for Property Rules.

## Before you begin

- Property Rules is installed.
- You can edit the relevant element type under **Settings → Element Types**.
- The element type has a True/false property `displayLink`, a link property, a link-title property, and an icon property.
- You can edit content that uses the element type.

## Create the rule

1. Open **Settings → Element Types**, choose **Journey Card**, and select **Property Rules**.
2. Add an enabled rule named for the behavior, such as **Show link details when enabled**.
3. In **When**, add a condition for `displayLink` **is ticked**.
4. In **Then**, add the link property as a target:
   - When the condition matches: show it and make it required.
   - Otherwise: hide it and make it optional.
5. Add the link-title property with the same matching and otherwise behavior.
6. Add the icon property:
   - When the condition matches: show it and leave it optional.
   - Otherwise: hide it and leave it optional.
7. Use **Try it** with `displayLink` both ticked and unticked. Confirm that the fields appear only for the matching case.
8. Save the rule.

## Verify it in content

1. Open a content item that uses **Journey Card**.
2. With `displayLink` unticked, confirm the link, title, and icon fields are hidden.
3. Tick `displayLink`; confirm the fields appear and the link and title are required.
4. Enter the required values and publish. Then untick `displayLink` and confirm the fields are hidden and no longer conditionally required.

## Expected result

The editor sees link fields only when the link is enabled. Hidden values are retained; hiding a field does not clear
previously entered data. The server checks conditional required fields again when publishing.

## Important limits

- Property Rules does not grant permission to access or edit a property.
- A draft can be saved without meeting conditional publish requirements.
- The rules do not run inside a block edited inline within a Rich Text Editor. Open that block in its own editor to
  see the editor behavior.

For details, see [Writing Rules](../writing-rules.md) and [Publish Validation](../publish-validation.md).

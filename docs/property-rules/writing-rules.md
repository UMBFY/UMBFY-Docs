# Writing Rules

A Property Rules rule has conditions and one or more target properties. Each target has separate behavior for when
the conditions match and when they do not.

## Add conditions

1. In **Settings → Document Types** or **Element Types**, open the type and select **Property Rules**.
2. Add or edit a rule and choose a property from the searchable picker.
3. Select one of the comparisons offered for that property's editor.
4. Combine conditions with **And**, **Or**, or **Not** as needed.

The available comparisons depend on the property editor. For example, a True/false property can be checked for
whether it is ticked or not ticked.

## Choose target behavior

Add the properties the rule should affect. For each property, choose behavior for both the matching and otherwise
branches:

| Setting | Available behavior |
| --- | --- |
| Visibility | Leave unchanged, show, or hide |
| Required | Leave unchanged, required, or optional |
| Editing | Leave unchanged, editable, disabled, or read-only |

Visibility and editing affect the editor experience only; they do not remove stored values or grant user
permissions. Test the rule with **Try it** before relying on it in an editorial workflow.

## Review problems

The rule editor reports problems with a rule and provides a **Try it** preview. The preview uses the same evaluator
as the editor behavior. The **Settings → Property Rules** view provides a central list of problems across rules.

For conditional required fields, see [Publish Validation](publish-validation.md).

# Property Rules Quick Start

Create a rule on a document type or element type, then test how the rule affects a property in the content editor.

## Before you begin

Install UMBFY Property Rules from the package source configured for your environment. Its package ID is
`UMBFY.Umbraco.PropertyRules`. Open **Settings → Document Types** (or **Element Types**) in the Backoffice.

## Create a rule

1. Open the document type or element type and select its **Property Rules** tab.
2. Add a rule, give it a clear name, and leave it enabled.
3. Add a condition and choose a property and comparison.
4. Add a target property, then choose its behavior when the condition matches and when it does not.
5. Use **Try it** to enter test values and review the result.
6. Save the rule and open content that uses the type to see the behavior.

Use a conditional **Required** setting when a property should be required only in a particular situation. The server
checks that requirement again when the content is published. See [Publish Validation](publish-validation.md).

## Next

- [Tutorials](tutorials/README.md) — configure a conditional link workflow
- [Writing Rules](writing-rules.md) — conditions, branches, and target behavior.
- [Publish Validation](publish-validation.md) — server-side checks and limitations.

# UMBFY Property Rules

Property Rules applies conditional behavior to Umbraco properties. An administrator defines conditions and chooses
what should happen to selected properties when those conditions match and when they do not.

Editors see the result while working in the Backoffice. Conditional required fields are also checked by the server
when content is published.

## What a rule can do

For each target property, a rule can:

- show or hide it;
- make it required or optional;
- leave it editable, disable editing, or make it read-only.

Hiding or disabling a property does not clear its saved value. Property Rules complements Umbraco permissions; it
does not grant access or replace authorization.

## Start here

| Guide | When to use it |
| --- | --- |
| [Quick Start](quick-start.md) | Create and test a first conditional rule. |
| [Writing Rules](writing-rules.md) | Configure conditions, branches, and target properties. |
| [Publish Validation](publish-validation.md) | Understand conditional requirements and their limits. |
| [Tutorials](tutorials/README.md) | Make link fields conditional on a True/false property. |

## Setup and help

- [Installation](installation.md)
- [Configuration](configuration.md)
- [Troubleshooting](troubleshooting.md)
- [FAQ](faq.md)

## Compatibility and dependencies

The package documentation lists Umbraco CMS 17.x and 18.x as supported. Property Rules does not require another
UMBFY package. Its package ID is `UMBFY.Umbraco.PropertyRules`.

## Support

For package help, include the Property Rules and Umbraco versions when reporting an issue. See
[Reporting Issues](../shared/reporting-issues.md); do not include passwords, connection strings, or other secrets
in a public report.

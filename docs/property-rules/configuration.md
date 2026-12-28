# Property Rules Configuration

Property Rules are configured in the Backoffice on the document type or element type they affect. Rule data is
structured; there is no expression language or script to configure.

## Configure rules

1. Open **Settings → Document Types** or **Settings → Element Types**.
2. Select the type and open its **Property Rules** tab.
3. Create or edit rules and use **Try it** to preview their behavior.
4. Open **Settings → Property Rules** to review reported problems across stored rules.

Rule setup requires access to Document Types. The read-only runtime feed requires Content access, so editors can
receive rule behavior without being able to rewrite the rules.

There are no package-specific `appsettings` options documented for configuring rule behavior. Use Umbraco user
permissions for access control; visibility and editing rules are not authorization.

## Next

- [Writing Rules](writing-rules.md)
- [Publish Validation](publish-validation.md)
- [Troubleshooting](troubleshooting.md)

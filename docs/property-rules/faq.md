# Property Rules FAQ

## Does hiding a property clear its value?

No. Hiding or disabling a property changes the editor behavior, not its stored value.

## Is a hidden or disabled property protected from unauthorized users?

No. Property Rules is not authorization. Use Umbraco user permissions to control access.

## Can an editor save a draft with a conditional required field empty?

Yes. Conditional requirements are enforced when publishing, not when saving a draft.

## Does a rule work inside a block edited inline in Rich Text Editor?

No. That editor does not provide the block workspace context needed for the rule UI. Open the block in its own
editor to apply the behavior; server-side publish checks still apply.

## How do I test a rule before using it?

Use **Try it** in the Property Rules editor. Enter test values and review the result before saving the rule.

## Where can I find rule problems?

Open **Settings → Property Rules** to see reported problems across stored rules.

# Promote a schema change to Development

This walkthrough moves a selected schema change from a source environment to a Development destination. Start with
non-production environments; Site Transfer changes schema, not content or media.

## Before you begin

- Site Transfer is installed and configured on both sites.
- Each site has the correct environment identity and type.
- The destination's API key is configured and the peer connection has been tested.
- Your user can access the Site Transfer section.

If connectivity is not ready, stop and follow [Environments](../environments.md) before continuing.

## Compare and prepare the change

1. On the source site, open **Site Transfer → Sync & Deploy**.
2. In **1. Select**, choose the source and Development destination.
3. In **2. Compare**, review the differences and any dependencies included with the selected schema items.
4. In **3. Review**, select only the changes intended for Development and read the plan before proceeding.
5. Submit the plan for approval. Approval is bound to the exact plan; if either environment's schema changes, compare and plan again.

## Execute and verify

1. After approval, use **4. Deploy** to execute the plan against Development.
2. Open **Activity** to follow progress and review the deployment record.
3. Run **Verification** to independently compare the destination with the approved plan.
4. Treat the promotion as complete only after verification confirms the expected result.

## Expected result

The deployment history records the plan, approval, execution, and verification outcome. Only the selected schema
items are in scope; for content and media, see [Push and Pull Content](../push-and-pull.md).

## If something goes wrong

- If the connection test fails, check the destination URL, API key, HTTPS requirements, and
  [Troubleshooting](../troubleshooting.md).
- If the plan is stale or will not execute, compare again and create a new plan rather than trying to force the old one.
- If execution is incomplete, inspect **Activity**, then assess the supported recovery options in
  [Recovery](../recovery.md).
- Some promotion actions depend on the configured edition. See [Editions and Licensing](../editions-and-licensing.md).

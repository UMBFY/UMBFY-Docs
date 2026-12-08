# Coordinate edits with another editor

Use this walkthrough to see another editor's presence on a content item and respond safely when that item changes.

## Before you begin

- Collaboration is installed and the site has restarted.
- You have two Backoffice users who can access the same content item.
- Open two browser sessions, one signed in as each user. Collaboration is advisory; it does not lock the item.

## Work through a shared edit

1. In both sessions, reload the Backoffice and open **Team Pulse** in the header.
2. Confirm that each user can see the other as online.
3. Open the same content item in both sessions. Each editor should see the other's presence on that item.
4. In the second session, make a small change and save or publish it.
5. In the first session, read the change notification and choose **Review latest**.
6. Compare the latest item with your own unsaved work. Reconcile deliberately before saving; Collaboration does not merge changes automatically.

## Expected result

The first editor is told the item changed and can review the latest state instead of unknowingly saving an older
version. Umbraco permissions and version history remain in effect.

## If presence does not appear

- If **Team Pulse** says **Connecting…** or **Unavailable**, check that the proxy allows WebSockets to
  `/umbraco/collaborationHub`; editing and publishing continue while awareness is unavailable.
- On a load-balanced site, in-memory presence is local to each node. Follow
  [Load-balanced Setup](../load-balanced-setup.md) to configure shared Redis presence.
- If you can open the item but cannot see a colleague on it, check the
  [Presence guide](../presence.md#privacy) and the user's access to that item.

## Next

- [Editing Awareness](../editing-awareness.md)
- [Presence](../presence.md)
- [Troubleshooting](../troubleshooting.md)

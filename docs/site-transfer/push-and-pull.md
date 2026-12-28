# Push and Pull Content

**What it does.** Sends a page, media item or document type to another environment, or fetches it from one.

**Where to find it.** The menu of a page, a media item or a document type: **Push to…** or **Pull from…**.

**Required permissions.** A user group with the permission to deploy. People can only send or replace items within
their own start nodes.

**On the other site.** To push, it must allow inbound deployments, which are off by default, and you need its deploy
key. To pull, its read key is enough. See [Configuration](configuration.md).

## Step-by-step

1. Open the menu of the item and choose **Push to…** or **Pull from…**.
2. Pick the environment. Choose whether to include everything below the item and the media it uses.
3. Check the changes. Anything the other site is missing, such as a document type or a parent page, is listed too.
4. Deploy. Depending on the rules of the target, you may have to confirm or wait for an approval.

Site Transfer then checks the result on the target.

## What happens to your content

- A page is sent as it is **published**. Changes that are only saved are not sent.
- A page that was never published arrives as a draft.
- You are told when an item was edited on the target since its last deployment. Deploying replaces those edits.
- Items that no longer exist on the source are listed as deletes. They are not selected for you, and they go to the
  recycle bin.

## Undo a deployment

Open **Site Transfer → Activity** and choose **Roll back**. This restores the content, media files and schema.

Rolling back a property that was removed brings back the property, but not the values that were in it.

## Limitations

- Up to 2,000 content and media items at a time.
- Each file must fit within the request size limit of the target site and any proxy in front of it.
- Media types are not deployed. Both sites need the ones you use.
- Members, users, hostnames, public access, version history and schedules are not deployed.
- Both sites need the same version of Site Transfer.

## Related

- [Environments](environments.md)
- [Compare and Drift](compare-and-drift.md)
- [Security](security.md)

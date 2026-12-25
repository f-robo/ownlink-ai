---
name: ownlink
description: Share files or folders from the person's own computer with an Ownlink link, make a link for receiving files, or check, pause, change or delete their Ownlink links. Use when the person mentions Ownlink, or asks to share or send a file from their computer by link.
---

# Ownlink

Ownlink shares files straight from the person's computer: whoever opens a link downloads from
that computer, so nothing is uploaded first. The Ownlink tools come from the `ownlink` MCP
server.

## Finding what to share

1. `list_shared_folders` gives the folders the person allowed on a computer. Only these, and
   what is inside them, can be listed or linked.
2. `list_folder` with a path from step 1 (or from an earlier `list_folder`) shows files and
   folders with their full paths.
3. Pass those exact paths to `create_link` (or a folder to `create_upload_link`).

The folder or file the person names is often inside a shared folder: when step 1 does not show
it, look inside each shared folder with `list_folder` before saying it is not shared. If it is
not there either, say that it has to be inside a folder they shared in the Ownlink app on that computer.

## Making a link

- `create_link` returns the `url` to give out. Mention the expiry and any download limit.
- Set `for` when the person says who the link is for; it helps them find it later.
- Set `password` only when the person asks for one, and remind them to pass it on themselves.
- A link for receiving files (`create_upload_link`) lets anyone with it send files into that
  folder without seeing what is already there.

## Managing links

- `list_links` (with `state` or `search`) and `get_link` read; they change nothing.
- `update_link` pauses, resumes or changes a link. `delete_link` removes it for good; files on
  the computer are never touched.
- `link_activity` shows who opened or downloaded, from the history kept on the computer.

## When something is refused

- Computer off: the person turns it on and opens the Ownlink app, then tries again.
- Not included in the account's plan: say which feature it is and what still works (existing
  links can always be seen and managed). Do not suggest buying anything.

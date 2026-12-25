# Ownlink plugin for Claude

Ownlink shares files and folders straight from your own Mac or PC with a link: whoever opens
the link downloads from your computer, with no upload first. This plugin connects Claude to
your Ownlink account through Ownlink's remote MCP server, so you can ask Claude to share a
file, make a link for receiving files, see which links are open, or pause, change and delete
them. A short skill tells Claude how to use the tools well.

## Install

In Claude Code:

```
/plugin marketplace add f-robo/ownlink-ai
/plugin install ownlink@ownlink
```

Then run `/mcp` and sign in to Ownlink when asked. You approve the connection on an Ownlink
page and can disconnect it any time in your account settings.

## Requirements

- An Ownlink account (free at https://ownlink.f-robo.com).
- Looking in folders, making links to files and reading download history need the Lite plan
  and the computer on with the Ownlink app running. On Free, Claude can see and manage your
  existing links.

## Tools

| Tool | What it does |
| --- | --- |
| account_status | Plan, limits and computers (reads) |
| list_links / get_link | Your links and their details (reads) |
| list_shared_folders / list_folder | The folders you allowed, and what is inside (reads) |
| create_link / create_upload_link | New links to share or receive files (changes) |
| update_link | Pause, resume or change a link (changes) |
| delete_link | Delete a link; files stay on your computer (changes) |
| link_activity | Who opened or downloaded (reads) |

## Privacy

File contents never go to Claude. Claude sees names, sizes and paths
inside the folders you allowed, and the details of your links.
Privacy policy: https://ownlink.f-robo.com/privacy · Terms: https://ownlink.f-robo.com/terms

## Support

https://ownlink.f-robo.com/ai/ · gigasu@gmail.com

# DaedalCorp Pi-hole Lists

Custom Pi-hole blocklist and whitelist for corporate network management.

## Overview

This repository contains curated lists for Pi-hole to manage network access in a corporate environment. The blocklist restricts access to personal webmail and file sharing services, while the whitelist allows approved business tools.

## Files

- `daedalcorp-blocklist.txt` - Blocks personal webmail, file sharing, and P2P services
- `daedalcorp-whitelist.txt` - Allows Zoho services, AI tools, and Slack

## Blocklist

The blocklist blocks access to:

- **Webmail Platforms**: Gmail, Outlook, Yahoo Mail, ProtonMail, iCloud Mail, AOL, and others
- **File Sharing Services**: Dropbox, Google Drive, OneDrive, Box, WeTransfer, Mega, and many more
- **Peer-to-Peer**: BitTorrent sites and Usenet providers
- **Temporary File Hosts**: Various temporary and anonymous file sharing services

## Whitelist

The whitelist allows access to:

- **Zoho Services**: Zoho Mail and Zoho WorkDrive (all regional domains)
- **AI Tools**: Claude (Anthropic), ChatGPT (OpenAI), and Google Gemini
- **Collaboration**: Slack (all services including file sharing)

## Installation

### Add Blocklist to Pi-hole

1. Log into your Pi-hole admin console
2. Navigate to **Group Management** > **Adlists**
3. Add the raw URL for `daedalcorp-blocklist.txt`:
   ```
   https://raw.githubusercontent.com/[username]/[repo]/main/daedalcorp-blocklist.txt
   ```
4. Click **Add** and then **Update Gravity**

### Add Whitelist to Pi-hole

1. Navigate to **Whitelist** in the Pi-hole admin console
2. Manually add each domain from `daedalcorp-whitelist.txt`, or
3. Use the Pi-hole CLI to bulk import:
   ```bash
   while read domain; do
     [[ $domain =~ ^#.*$ || -z $domain ]] && continue
     pihole -w "$domain"
   done < daedalcorp-whitelist.txt
   ```

## Updating

The lists are updated periodically. To sync your Pi-hole with the latest version:

1. Navigate to **Tools** > **Update Gravity** in the Pi-hole admin console
2. Click **Update**

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Last Updated

2025-10-29

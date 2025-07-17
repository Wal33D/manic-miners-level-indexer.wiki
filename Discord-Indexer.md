# Discord Indexer

The Discord Indexer is a component of the Manic Miners Level Indexer that fetches and catalogs levels shared in Discord channels.

## Overview

This indexer monitors specified Discord channels for level attachments and automatically downloads and catalogs them.

## Configuration

Configure the Discord indexer in your `config.json`:

```json
{
  "sources": {
    "discord": {
      "enabled": true,
      "webhookUrl": "your-discord-webhook-url",
      "checkInterval": 3600
    }
  }
}
```

## Usage

```bash
# Run only Discord indexing
npm run index:discord

# Test Discord functionality
npm run test:discord
```

## Details

*Documentation in progress - more details coming soon*
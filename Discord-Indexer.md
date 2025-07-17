# Discord Indexer

The Discord Indexer is a component of the Manic Miners Level Indexer that fetches and catalogs levels shared in Discord forum channels.

## Overview

This indexer uses Playwright to navigate Discord channels and automatically downloads level attachments (.dat files) from forum posts. It features:

- Browser-based authentication (manual login support)
- Forum channel scraping with pagination
- Automatic .dat file detection and download
- Progress tracking to avoid re-downloading

## Configuration

Configure the Discord indexer in your `config.json`:

```json
{
  "sources": {
    "discord": {
      "enabled": true,
      "channels": [
        "https://discord.com/channels/580269696369164299/1139908458968252457"
      ]
    }
  }
}
```

### Configuration Options

- `enabled`: Whether to run the Discord indexer
- `channels`: Array of Discord forum channel URLs to index

## Usage

```bash
# Run only Discord indexing
npm run index:discord

# Test Discord functionality
npm run test:discord
```

## How It Works

1. **Browser Launch**: Opens a Chromium browser window using Playwright
2. **Manual Authentication**: Waits for user to log into Discord
3. **Channel Navigation**: Navigates to each configured forum channel
4. **Thread Scraping**: Iterates through ALL forum threads looking for .dat attachments
5. **File Download**: Downloads level files and creates catalog entries
6. **Progress Tracking**: Maintains `discord_processed.json` to avoid re-processing

**Note**: The indexer automatically processes ALL posts in each channel without any limits, ensuring a complete catalog.

## Authentication

The indexer requires manual Discord login:

1. When the browser opens, log into Discord manually
2. Navigate to any channel to confirm login
3. The indexer will automatically proceed once authenticated

## Output Structure

```
output/
├── levels/
│   ├── [level-id]/
│   │   ├── catalog.json
│   │   └── [level-name].dat
└── discord_processed.json
```

## API Reference

```typescript
class DiscordIndexer {
  constructor(
    channels: string[],
    outputDir: string
  )
  
  async indexDiscord(
    progressCallback?: (progress: IndexerProgress) => void
  ): Promise<IndexerResult>
}
```

## Troubleshooting

### Common Issues

1. **Login Timeout**: Ensure you log in within the 2-minute window
2. **Channel Access**: Verify you have access to the configured channels
3. **Rate Limiting**: Discord may rate limit scraping; the indexer automatically handles this
4. **Missing Attachments**: Some posts may have expired or deleted attachments

### Debug Mode

The indexer saves debug screenshots on errors:
- `discord-debug.png` - Screenshot at time of error

## Performance

- Typical speed: ~2-3 seconds per forum thread
- Parallel processing of multiple channels
- Automatic retry on transient failures
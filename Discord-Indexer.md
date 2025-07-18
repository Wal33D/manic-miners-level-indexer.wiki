# Discord Indexer

The Discord Indexer is a component of the Manic Miners Level Indexer that fetches and catalogs levels shared in Discord channels using the Discord API.

## Overview

This indexer uses the Discord API directly to scan channels for level attachments (.dat files). It features:

- Direct API access (no browser automation required)
- User token authentication
- Automatic retry with exponential backoff
- Progress tracking and state persistence
- Support for multiple channels
- Intelligent deduplication

## Configuration

### Prerequisites

You need a Discord user token to use this indexer. See [Discord Authentication Guide](../docs/DISCORD_AUTHENTICATION.md) for detailed instructions on obtaining your token.

### Configuration Options

Configure the Discord indexer in your `config.json`:

```json
{
  "sources": {
    "discord": {
      "enabled": true,
      "channels": [
        "683985075704299520",    // Old pre-v1 maps
        "1139908458968252457"    // Community levels (v1+)
      ]
    }
  }
}
```

### Environment Setup

Create a `.env` file with your Discord token:

```bash
DISCORD_TOKEN=your_discord_user_token_here
```

## Usage

```bash
# Run only Discord indexing
npm run index:discord

# Test Discord with limited messages
npm run test:discord:small

# Clear authentication cache
npm run index:discord -- --clear-auth
```

## How It Works

1. **Authentication**: Uses your Discord user token for API access
2. **Channel Scanning**: Fetches messages from specified channels
3. **Attachment Detection**: Identifies .dat file attachments
4. **Download & Validation**: Downloads levels and validates format
5. **Cataloging**: Creates metadata entries with Discord-specific information
6. **Progress Tracking**: Maintains state in `discord_direct_processed.json`

## API Implementation

The indexer uses Discord's REST API v10:

```typescript
class DiscordUnifiedIndexer {
  constructor(
    channels: string[],
    outputDir: string
  )
  
  async indexDiscord(
    progressCallback?: (progress: IndexerProgress) => void
  ): Promise<IndexerResult>
}
```

### Key Features

- **Rate Limiting**: Respects Discord's rate limits with automatic retry
- **Batch Processing**: Fetches messages in batches of 100
- **Error Recovery**: Continues processing after individual failures
- **Duplicate Detection**: Uses SHA-256 hashes to avoid duplicates

## Output Structure

```
output/
├── levels-discord/
│   └── [uuid]/
│       ├── catalog.json        # Level metadata
│       └── [filename].dat      # Original level file
├── discord_direct_processed.json   # Progress tracking
└── catalog_index.json          # Updated with Discord levels
```

### Catalog Metadata

Each level includes Discord-specific metadata:

```json
{
  "id": "uuid-v4",
  "metadata": {
    "title": "Level Name",
    "author": "Discord Username",
    "uploadDate": "2025-01-01T00:00:00Z",
    "source": "discord",
    "sourceUrl": "https://discord.com/channels/...",
    "channelId": "1139908458968252457",
    "messageId": "1234567890",
    "formatVersion": "v1",
    "fileSize": 12345,
    "fileHash": "sha256:..."
  }
}
```

## Channels

The indexer supports multiple Discord channels:

### Old Pre-v1 Maps (683985075704299520)
- Contains levels from the original Rock Raiders era
- Many classic community creations
- Various format versions

### Community Levels v1+ (1139908458968252457)
- Modern levels using v1/v2 formats
- Active community contributions
- Higher quality metadata

## Authentication

### Token Security

- Store tokens in `.env` file (never commit!)
- Tokens are cached locally with encryption
- Use `--clear-auth` to clear cached credentials

### Token Management

```bash
# Clear authentication cache
npm run index:discord -- --clear-auth

# Set token via environment variable
export DISCORD_TOKEN=your_token_here
npm run index:discord
```

## Troubleshooting

### Common Issues

1. **401 Unauthorized**: Token is invalid or expired
   - Solution: Update your Discord token in `.env`

2. **403 Forbidden**: No access to channel
   - Solution: Ensure you're a member of the Discord server

3. **429 Rate Limited**: Too many requests
   - Solution: The indexer will automatically retry with backoff

4. **Network Errors**: Connection issues
   - Solution: Check internet connection, indexer will resume

### Debug Mode

Enable debug logging for troubleshooting:

```typescript
logger.debug('Discord API request:', { channel, limit });
```

## Performance

- Processes ~50-100 messages per second
- Downloads run in parallel (configurable)
- Automatic resume from interruptions
- Efficient duplicate detection

## Best Practices

1. **Initial Run**: Expect the first run to take time (processes all history)
2. **Incremental Updates**: Subsequent runs only process new messages
3. **Token Security**: Never share or commit your Discord token
4. **Rate Limits**: Don't run multiple instances simultaneously
5. **Error Handling**: Check logs for any failed downloads

## Integration

The Discord indexer integrates seamlessly with:
- Master catalog system
- Deduplication across all sources
- Unified progress tracking
- Standard output format

## Contributing

When contributing to the Discord indexer:
1. Never commit tokens or authentication data
2. Test with small message limits first
3. Handle Discord API changes gracefully
4. Maintain backward compatibility
# Hognose Indexer

The Hognose Indexer is a specialized component of the Manic Miners Level Indexer that automatically fetches and catalogs procedurally generated levels from the [Hognose project](https://github.com/charredUtensil/hognose).

## Overview

Hognose is a procedural map generator for Manic Miners that creates randomly generated cavern layouts. The Hognose Indexer monitors the GitHub releases of the Hognose project and automatically downloads level packs as they become available.

### What is Hognose?

Created by [charredUtensil](https://github.com/charredUtensil), Hognose is an innovative procedural map generator that brings endless variety to Manic Miners gameplay. The project uses sophisticated algorithms to generate authentic-feeling cave systems that could have been designed for the original Rock Raiders game.

Key features of Hognose levels:
- Procedurally generated cave systems
- Multiple biome types (rock, ice, lava)
- Balanced resource distribution
- Authentic Rock Raiders gameplay feel

## Configuration

Configure the Hognose indexer in your `config.json`:

```json
{
  "sources": {
    "hognose": {
      "enabled": true,
      "githubRepo": "charredUtensil/hognose"
    }
  }
}
```

### Configuration Options

- `enabled`: Whether to run the Hognose indexer
- `githubRepo`: GitHub repository to monitor (default: "charredUtensil/hognose")

## Usage

### Running the Indexer

```bash
# Run only Hognose indexing
npm run index:hognose

# Quick test with limited levels
npm run test:hognose:quick

# Full test of Hognose functionality
npm run test:hognose

# Verify all 256 levels are indexed
npm run verify:hognose
```

## How It Works

1. **GitHub API Integration**: Queries GitHub releases API for available level packs
2. **Release Processing**: Downloads ZIP files from release assets
3. **Level Extraction**: Extracts .dat files from downloaded archives
4. **Metadata Generation**: Creates catalog entries with procedural generation info
5. **State Tracking**: Maintains processed releases in `hognose_releases.json`

### Release Structure

Hognose releases typically contain:
```
hognose-v1.0.0.zip
├── LEVEL01.DAT
├── LEVEL02.DAT
├── ...
└── LEVEL256.DAT
```

## API Reference

```typescript
class HognoseIndexer {
  constructor(
    githubRepo: string,
    outputDir: string
  )
  
  async indexHognose(
    progressCallback?: (progress: IndexerProgress) => void
  ): Promise<IndexerResult>
}
```

### Key Methods

- `fetchHognoseReleases()`: Retrieves releases from GitHub API
- `processHognoseRelease()`: Downloads and extracts level packs
- `processLevel()`: Creates catalog entry for each level

## Output Structure

```
output/
├── levels-hognose/
│   └── [uuid]/
│       ├── catalog.json        # Level metadata
│       └── LEVEL[XX].DAT       # Procedural level file
├── hognose_releases.json       # Release tracking
└── catalog_index.json          # Updated with Hognose levels
```

### Catalog Metadata

Each Hognose level includes:

```json
{
  "id": "uuid-v4",
  "metadata": {
    "title": "LEVEL42",
    "author": "Hognose",
    "description": "Procedurally generated level from Hognose",
    "source": "hognose",
    "sourceUrl": "https://github.com/charredUtensil/hognose/releases/...",
    "releaseId": "v1.0.0",
    "releaseDate": "2024-01-01T00:00:00Z",
    "formatVersion": "v1",
    "fileSize": 12345,
    "fileHash": "sha256:...",
    "tags": ["procedural", "hognose"]
  }
}
```

## Level Management

### Processing Strategy

The indexer processes Hognose releases intelligently:

1. **Latest Release Only**: By default, only indexes the most recent release
2. **Automatic Updates**: Detects new releases and updates the catalog
3. **Clean Replacement**: Removes old levels when processing new releases
4. **State Persistence**: Tracks processed releases to avoid redownloading

### Manual Control

```typescript
// Process all historical releases (not just latest)
await indexer.indexHognose(callback, { latestOnly: false });

// Force reprocess existing releases
await indexer.indexHognose(callback, { forceReprocess: true });
```

## GitHub API Considerations

### Rate Limiting

- The indexer respects GitHub's API rate limits
- Unauthenticated: 60 requests/hour
- Authenticated: 5000 requests/hour (if GitHub token provided)

### Authentication (Optional)

For higher rate limits, provide a GitHub token:

```bash
# In .env file
GITHUB_TOKEN=your_github_personal_access_token
```

## Performance

- Typical processing time: 1-2 seconds for 256 levels
- Efficient ZIP extraction in memory
- Parallel processing of level files
- Automatic cleanup of temporary data

## Troubleshooting

### Common Issues

1. **GitHub API Rate Limit**
   - Solution: Wait for rate limit reset or provide GitHub token

2. **No Releases Found**
   - Solution: Verify repository name and check for public releases

3. **ZIP Extraction Fails**
   - Solution: Check available disk space and permissions

4. **Duplicate Levels**
   - Solution: The indexer automatically handles deduplication

### Debug Information

Enable debug logging:
```typescript
logger.debug('Processing Hognose release:', release.tag_name);
```

## Integration Features

- **Cross-Source Deduplication**: Prevents duplicates across all sources
- **Unified Catalog**: Integrates seamlessly with master catalog
- **Progress Tracking**: Real-time updates during processing
- **Error Recovery**: Continues processing after individual failures

## Best Practices

1. **Initial Setup**: First run downloads all 256 levels
2. **Regular Updates**: Run periodically to check for new releases
3. **Verification**: Use `npm run verify:hognose` to ensure completeness
4. **Resource Usage**: Monitor disk space (each release ~5-10MB)

## Contributing

When working with the Hognose indexer:

1. Maintain compatibility with GitHub API v3
2. Preserve level naming conventions
3. Handle missing or corrupted releases gracefully
4. Test with both single and multiple releases
5. Ensure proper cleanup of temporary files

## Credits

Special thanks to [charredUtensil](https://github.com/charredUtensil) for creating Hognose and providing the community with endless procedurally generated content for Manic Miners!
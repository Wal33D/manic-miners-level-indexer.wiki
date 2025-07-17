# Hognose Indexer

The Hognose Indexer is a specialized component of the Manic Miners Level Indexer that automatically fetches and catalogs procedurally generated levels from the [Hognose project](https://github.com/charredUtensil/hognose).

## Overview

Hognose is a procedural map generator for Manic Miners that creates randomly generated cavern layouts. The Hognose Indexer monitors the GitHub releases of the Hognose project and automatically downloads new level packs as they become available.

### What is Hognose?

Created by [charredUtensil](https://github.com/charredUtensil), Hognose is an innovative procedural map generator that brings endless variety to Manic Miners gameplay. The project represents a fascinating exploration of algorithmic content generation, creating maps that feel authentic to the original Rock Raiders experience.

Hognose creates procedurally generated maps using:
- Rule-based terrain generation
- Support for different biomes (lava, ice caverns, etc.)
- Hand-crafted generation rules (not AI-based)
- Maps designed to feel like they could have been created in 1999

**Note:** The original Hognose project is now deprecated in favor of [groundHog](https://github.com/charredUtensil/groundhog), but existing releases remain available.

## How It Works

1. **GitHub Release Monitoring**: The indexer polls the Hognose GitHub repository for new releases
2. **Asset Detection**: Identifies ZIP files containing `.dat` level files in release assets
3. **Download & Extraction**: Downloads and extracts level packs automatically
4. **Cataloging**: Creates metadata for each level including:
   - Level ID and title (extracted from filename)
   - Author attribution (Hognose)
   - Release information and tags
   - File hashes for deduplication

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

## Usage

### Running the Indexer

```bash
# Run only Hognose indexing
npm run index:hognose

# Test Hognose functionality
npm run test:hognose

# Verify all 256 levels are properly indexed
npm run verify:hognose
```

### Progress Tracking

The indexer maintains a `hognose_processed.json` file to track which releases have been processed, preventing duplicate downloads.

## Release Management

The HognoseIndexer includes intelligent release management:

### Default Behavior
- Only processes the **latest release** (not all historical releases)
- Automatically detects new releases
- When a new release is found, clears old levels and indexes the new set
- Maintains only the most current set of 256 levels

### Advanced Options

```typescript
const indexer = new HognoseIndexer('charredUtensil/hognose', './output');

// Default: Process latest release only, auto-replace on new release
await indexer.indexHognose();

// Process all historical releases
await indexer.indexHognose(undefined, { latestOnly: false });

// Force replace all existing levels
await indexer.indexHognose(undefined, { replaceExisting: true });

// Prevent auto-replacement on new release detection
await indexer.indexHognose(undefined, { replaceExisting: false });
```

### Manual Level Management

Clear all Hognose levels manually:

```typescript
const catalogManager = new CatalogManager('./output');
await catalogManager.loadCatalogIndex();

// Clear all Hognose levels
const cleared = await catalogManager.clearLevelsBySource(MapSource.HOGNOSE);
console.log(`Cleared ${cleared} Hognose levels`);
```

## API Reference

### HognoseIndexer Class

```typescript
class HognoseIndexer {
  constructor(githubRepo: string, outputDir: string)
  
  async indexHognose(progressCallback?: (progress: IndexerProgress) => void): Promise<IndexerResult>
}
```

### Key Methods

- `fetchHognoseReleases()`: Retrieves release list from GitHub API
- `processHognoseRelease()`: Downloads and extracts level packs
- `createLevelFromDatFile()`: Generates catalog metadata for each level

## Output Structure

Processed levels are stored in:
```
output/
├── levels/
│   ├── [level-id]/
│   │   ├── catalog.json
│   │   └── [level-name].dat
└── hognose_processed.json
```

## Integration

The Hognose indexer integrates with the master indexing system and can run alongside Discord and Internet Archive indexers for comprehensive level collection.

## Performance

- Typical indexing time: ~1-2 seconds for hundreds of levels
- Efficient parallel processing of release assets
- Automatic cleanup of temporary files

## Troubleshooting

### Common Issues

1. **GitHub API Rate Limiting**: The indexer respects GitHub's rate limits. If you hit limits, wait before retrying.
2. **Missing Releases**: Ensure the configured repository exists and has public releases.
3. **Extraction Errors**: Check disk space and permissions for temporary directories.

### Debug Logging

Enable debug logging to see detailed operation information:
```javascript
logger.debug('Fetching Hognose releases from:', apiUrl);
```

## Credits

Special thanks to [charredUtensil](https://github.com/charredUtensil) for creating the amazing Hognose procedural map generator. Their dedication to preserving and enhancing the Rock Raiders experience through algorithmic content generation has provided the community with hundreds of unique, playable levels.

## Contributing

When contributing to the Hognose indexer:
1. Maintain compatibility with existing catalog format
2. Preserve deduplication logic
3. Handle edge cases (empty releases, missing assets)
4. Add appropriate error handling and logging
# Manic Miners Level Indexer Wiki

Welcome to the manic-miners-level-indexer wiki!

## Overview

The Manic Miners Level Indexer is a comprehensive TypeScript-based indexing system that automatically collects and catalogs custom levels for Manic Miners (Rock Raiders) from multiple community sources. It provides automated discovery, validation, and cataloging of custom levels with rich metadata, making it easy for players to find and enjoy community content.

## Source Indexers

### Active Indexers
- **[Discord Indexer](Discord-Indexer)** - Fetches community-created levels shared in Discord channels using the Discord API
- **[Hognose Indexer](Hognose-Indexer)** - Indexes procedurally generated levels from charredUtensil's Hognose project
- **[Internet Archive Indexer](Internet-Archive-Indexer)** - Discovers and downloads level collections from Archive.org

## Quick Start

1. Clone the repository:
   ```bash
   git clone https://github.com/Wal33D/manic-miners-level-indexer.git
   cd manic-miners-level-indexer
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create your `config.json`:
   ```json
   {
     "outputDir": "./output",
     "sources": {
       "archive": {
         "enabled": true,
         "searchQueries": ["manic miners level"],
         "maxConcurrentDownloads": 5
       },
       "discord": {
         "enabled": true,
         "channels": [
           "683985075704299520",
           "1139908458968252457"
         ]
       },
       "hognose": {
         "enabled": true,
         "githubRepo": "charredUtensil/hognose"
       }
     }
   }
   ```

4. Set up Discord authentication (if using Discord indexer):
   ```bash
   # Create .env file with your Discord user token
   echo "DISCORD_TOKEN=your_token_here" > .env
   ```

5. Run indexing:
   ```bash
   npm run index              # Index all sources
   npm run index:discord      # Index only Discord
   npm run index:hognose      # Index only Hognose
   npm run index:archive      # Index only Archive
   ```

## Core Features

### 🔄 Multi-Source Aggregation
- Combines levels from GitHub releases, Discord channels, and Internet Archive
- Maintains source attribution and metadata
- Handles different file formats and archive structures

### 📦 Intelligent Deduplication
- SHA-256 hash-based duplicate detection across all sources
- Preserves the highest quality version
- Tracks source provenance

### 📊 Comprehensive Metadata
- Extracts title, author, description, and tags
- Detects format versions (below-v1, v1, v2)
- Maintains file hashes and timestamps
- Preserves source-specific information

### 🔧 Modular Architecture
- Plugin-based indexer system
- Shared utilities and validation
- Full TypeScript type safety
- Comprehensive test coverage

## Output Structure

```
output/
├── catalog_index.json          # Master catalog of all levels
├── master_index.json          # Enhanced index with statistics
├── levels-archive/            # Archive.org levels
│   ├── catalog_index.json    # Source-specific catalog
│   └── [uuid]/               # Individual level directory
│       ├── catalog.json      # Level metadata
│       └── level.dat         # Game data file
├── levels-discord/           # Discord levels
│   └── [uuid]/
│       ├── catalog.json
│       └── level.dat
├── levels-hognose/          # Hognose repository levels
│   └── [uuid]/
│       ├── catalog.json
│       └── level.dat
├── discord_direct_processed.json    # Discord indexing state
├── archive_state.json              # Archive indexer state
└── hognose_releases.json          # Hognose release tracking
```

## Advanced Usage

### Programmatic Access

```typescript
import { MasterIndexer, IndexerConfig } from 'manic-miners-level-indexer';
import { CatalogManager } from './src/catalog/catalogManager';

// Configure and run indexing
const config: IndexerConfig = {
  outputDir: './output',
  sources: {
    archive: { enabled: true },
    discord: { enabled: true, channels: ['1139908458968252457'] },
    hognose: { enabled: true }
  }
};

const indexer = new MasterIndexer(config);
await indexer.indexAll();

// Access indexed levels
const catalog = new CatalogManager('./output');
await catalog.loadCatalogIndex();

const allLevels = await catalog.getAllLevels();
const discordLevels = await catalog.getLevelsBySource(MapSource.DISCORD);

// Get statistics
const stats = await indexer.getCatalogStats();
console.log(`Total levels: ${stats.totalLevels}`);
```

### Custom Configuration

See individual indexer pages for detailed configuration options:
- Discord channel selection and authentication
- Archive.org search queries and concurrency
- Hognose repository configuration

## Development

### Testing

```bash
npm test                    # Run unit tests
npm run test:coverage       # Generate coverage report
npm run test:quick          # Quick integration test
npm run test:all            # Full integration test
npm run test:analysis       # Test with detailed analysis
```

### Code Quality

```bash
npm run lint                # Run ESLint
npm run format              # Format with Prettier
npm run type-check          # Check TypeScript types
```

## System Requirements

- Node.js >= 18.0.0
- 4GB+ RAM recommended
- ~2GB disk space for full index
- Internet connection for downloading
- Discord user token (for Discord indexing)

## Contributing

We welcome contributions! Key areas:
- New indexer sources
- Improved validation algorithms
- Performance optimizations
- Documentation improvements

Please ensure:
- All tests pass (`npm test`)
- No TypeScript/ESLint errors (`npm run type-check && npm run lint`)
- Code is formatted (`npm run format`)
- Documentation is updated

## Support

- [GitHub Issues](https://github.com/Wal33D/manic-miners-level-indexer/issues) - Bug reports and feature requests
- [Documentation](https://github.com/Wal33D/manic-miners-level-indexer/tree/main/docs) - Detailed guides

## License

MIT License - See LICENSE file for details
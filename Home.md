# Manic Miners Level Indexer Wiki

Welcome to the manic-miners-level-indexer wiki!

## Overview

The Manic Miners Level Indexer is a unified indexing system that combines multiple sources to create a comprehensive catalog of Manic Miners (Rock Raiders) custom levels. It automatically discovers, downloads, and catalogs levels from various community sources while generating visual previews and maintaining searchable metadata.

## Source Indexers

### Active Indexers
- **[Hognose Indexer](Hognose-Indexer)** - Indexes 256 procedurally generated levels from charredUtensil's Hognose project
- **[Discord Indexer](Discord-Indexer)** - Fetches community-created levels shared in Discord forum channels
- **[Internet Archive Indexer](Internet-Archive-Indexer)** - Discovers and downloads level collections from the Internet Archive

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
     "tempDir": "./temp",
     "generateThumbnails": true,
     "generateScreenshots": true,
     "sources": {
       "archive": { "enabled": true },
       "discord": { "enabled": true },
       "hognose": { "enabled": true }
     }
   }
   ```

4. Run indexing:
   ```bash
   npm run index              # Index all sources
   npm run index:hognose      # Index only Hognose
   npm run index:discord      # Index only Discord
   npm run index:archive      # Index only Archive
   ```

## Core Features

### 🔄 Multi-Source Aggregation
- Combines levels from GitHub releases, Discord channels, and Internet Archive
- Maintains source attribution and metadata
- Handles different file formats and archive structures

### 📦 Intelligent Deduplication
- SHA-256 hash-based duplicate detection
- Preserves the highest quality version
- Tracks source provenance

### 🖼️ Visual Processing
- Generates thumbnails (200x200) and screenshots (800x600)
- Renders .dat files using biome-accurate colors
- Supports all Rock Raiders terrain types

### 📊 Progress Tracking
- Real-time progress updates during indexing
- Resume capability for interrupted operations
- Detailed error reporting and logging

### 🔧 Modular Architecture
- Plugin-based indexer system
- Shared utilities and rendering engine
- TypeScript for type safety

## Output Structure

```
output/
├── levels/                    # Individual level directories
│   └── [uuid]/
│       ├── catalog.json       # Level metadata
│       ├── level.dat          # Original level file
│       ├── thumbnail.png      # 200x200 preview
│       └── screenshot.png     # 800x600 preview
├── catalog_index.json         # Master catalog index
├── master_index.json          # Searchable index with statistics
├── archive_state.json         # Archive indexer state
├── discord_processed.json     # Discord progress tracking
└── hognose_processed.json     # Hognose release tracking
```

## Advanced Usage

### Catalog Management

```typescript
// Access indexed levels programmatically
import { CatalogManager } from './src/catalog/catalogManager';

const catalog = new CatalogManager('./output');
await catalog.loadCatalogIndex();

const allLevels = await catalog.getAllLevels();
const hognoseLevels = await catalog.getLevelsBySource(MapSource.HOGNOSE);
```

### Custom Configuration

See individual indexer pages for detailed configuration options:
- Search queries for Internet Archive
- Discord channel selection
- Concurrent download limits
- Rendering preferences

## Development

### Testing

```bash
npm test                    # Run unit tests
npm run test:coverage       # Generate coverage report
npm run test:discord        # Test Discord indexer
npm run test:hognose        # Test Hognose indexer
npm run verify:hognose      # Verify all 256 levels indexed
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

## Contributing

We welcome contributions! Key areas:
- New indexer sources
- Improved rendering algorithms
- Performance optimizations
- Documentation improvements

Please ensure:
- All tests pass
- Code follows existing patterns
- TypeScript types are properly defined
- Documentation is updated

## Support

- [GitHub Issues](https://github.com/Wal33D/manic-miners-level-indexer/issues) - Bug reports and feature requests
- [Discord Community](https://discord.gg/manicminers) - Questions and discussions

## License

MIT License - See LICENSE file for details

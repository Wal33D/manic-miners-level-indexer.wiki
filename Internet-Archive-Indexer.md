# Internet Archive Indexer

The Internet Archive Indexer is a component of the Manic Miners Level Indexer that discovers and catalogs levels from Archive.org's extensive collection of Manic Miners community content.

## Overview

This indexer leverages Archive.org's advanced search API to find and download Manic Miners levels. It features:

- Advanced search query support with multiple queries
- Concurrent downloads with progress tracking
- ZIP file extraction and .dat file detection
- Comprehensive metadata preservation
- State persistence for resume capability
- Intelligent duplicate detection

## Configuration

Configure the Archive indexer in your `config.json`:

```json
{
  "sources": {
    "archive": {
      "enabled": true,
      "baseUrl": "https://archive.org/advancedsearch.php",
      "searchQueries": [
        "manic miners level",
        "rock raiders custom level",
        "rock raiders map pack"
      ],
      "maxConcurrentMetadata": 5,
      "maxConcurrentDownloads": 3,
      "skipExisting": true
    }
  }
}
```

### Configuration Options

- `enabled`: Whether to run the Archive indexer
- `baseUrl`: Internet Archive search API endpoint (default shown)
- `searchQueries`: Array of search queries to find levels
- `maxConcurrentMetadata`: Concurrent metadata fetches (default: 5)
- `maxConcurrentDownloads`: Simultaneous downloads (default: 3)
- `skipExisting`: Skip already processed items (default: true)

## Usage

```bash
# Run only Archive indexing
npm run index:archive

# Quick test with limited items
npm run test:archive:quick

# Full Archive test
npm run test:archive
```

## How It Works

### Architecture

The indexer uses a modular architecture with specialized components:

1. **MetadataFetcher**: Handles API queries and metadata retrieval
2. **DownloadManager**: Manages concurrent downloads with progress
3. **StateManager**: Persists state for resume capability
4. **InternetArchiveIndexer**: Orchestrates the indexing process

### Processing Flow

1. **Search Phase**: Queries Archive.org for all matching items
2. **Metadata Collection**: Fetches detailed metadata for each item
3. **Download Queue**: Downloads items with progress tracking
4. **Archive Processing**: Extracts .dat files from ZIP archives
5. **Catalog Creation**: Generates metadata entries for each level
6. **State Persistence**: Saves progress for resume capability

## Search Queries

The indexer supports Archive.org's advanced search syntax:

### Basic Searches
```
"manic miners level"
"rock raiders custom"
```

### Boolean Operators
```
"manic miners" AND (level OR map)
"rock raiders" AND custom NOT demo
```

### Field-Specific Searches
```
creator:"username" AND title:"level pack"
collection:"opensource_media" AND description:"manic miners"
```

### Multiple Queries

Configure multiple search queries to cast a wider net:

```json
"searchQueries": [
  "manic miners level",
  "rock raiders custom level",
  "(manic miners OR rock raiders) AND (map OR level)"
]
```

## Output Structure

```
output/
├── levels-archive/
│   ├── catalog_index.json      # Source-specific catalog
│   └── [uuid]/
│       ├── catalog.json        # Level metadata
│       ├── level.dat           # Game level file
│       └── README.txt          # Optional documentation
├── archive_state.json          # Progress tracking
└── catalog_index.json          # Master catalog
```

### Catalog Metadata

Each level includes comprehensive metadata:

```json
{
  "id": "uuid-v4",
  "metadata": {
    "title": "Custom Level Pack",
    "author": "Archive Uploader",
    "description": "Original description from Archive.org",
    "source": "archive",
    "sourceUrl": "https://archive.org/details/identifier",
    "archiveMetadata": {
      "identifier": "unique-archive-id",
      "collection": ["opensource_media"],
      "creator": "Original Creator",
      "date": "2024-01-01",
      "subject": ["games", "manic miners"]
    },
    "uploadDate": "2024-01-01T00:00:00Z",
    "formatVersion": "v1",
    "fileSize": 12345,
    "fileHash": "sha256:..."
  }
}
```

## API Reference

```typescript
class InternetArchiveIndexer {
  constructor(
    config: ArchiveConfig,
    outputDir: string
  )
  
  async indexArchive(
    progressCallback?: (progress: IndexerProgress) => void
  ): Promise<IndexerResult>
}
```

### Progress Updates

The progress callback provides detailed status:

```typescript
interface IndexerProgress {
  phase: 'search' | 'metadata' | 'download' | 'extract' | 'complete'
  current: number
  total: number
  message: string
  itemName?: string
}
```

## Performance Optimization

### Concurrent Processing

- Metadata fetching: Up to 5 concurrent requests
- Downloads: Up to 3 simultaneous downloads
- Configurable limits to balance speed and stability

### Memory Efficiency

- Streaming downloads (no full file buffering)
- Incremental ZIP extraction
- Automatic cleanup of temporary files

### Resume Capability

The indexer maintains state in `archive_state.json`:

```json
{
  "processedItems": ["item1", "item2"],
  "lastUpdated": "2024-01-01T00:00:00Z",
  "version": "1.0.0"
}
```

To force a complete re-index:
```bash
rm output/archive_state.json
npm run index:archive
```

## Troubleshooting

### Common Issues

1. **Rate Limiting (429 errors)**
   - Solution: Reduce concurrent limits in configuration
   - Wait before retrying

2. **Large Downloads Timeout**
   - Solution: Some archive items are very large
   - The indexer will skip and continue

3. **Corrupted ZIP Files**
   - Solution: Automatically skipped with error logging
   - Check logs for details

4. **No .dat Files Found**
   - Solution: Some archives don't contain level files
   - Normal behavior, indexer continues

### Debug Mode

Enable detailed logging:

```bash
# Set log level
export LOG_LEVEL=debug
npm run index:archive
```

## Best Practices

1. **Start with Specific Queries**: Test with targeted searches first
2. **Monitor First Run**: Initial indexing may take hours
3. **Check Logs**: Review errors for problematic items
4. **Incremental Updates**: Subsequent runs only process new items
5. **Disk Space**: Ensure adequate space for downloads

## Archive.org Integration

### Metadata Preservation

The indexer preserves all Archive.org metadata:
- Original identifiers and URLs
- Creator attribution
- Upload dates and descriptions
- Collection and subject tags
- Related items and references

### Respectful Usage

- Implements rate limiting
- Caches processed items
- Avoids redundant downloads
- Follows robots.txt guidelines

## Error Handling

The indexer handles various failure modes:

1. **Network Errors**: Automatic retry with backoff
2. **Corrupt Files**: Skip and continue processing
3. **Missing Metadata**: Use defaults and log warnings
4. **API Failures**: Graceful degradation

## Contributing

When working with the Archive indexer:

1. Respect Archive.org's terms of service
2. Implement proper error handling
3. Preserve all attribution metadata
4. Test with various archive formats
5. Consider API rate limits

## Performance Metrics

Typical performance characteristics:
- Search phase: 1-2 seconds per query
- Metadata fetch: ~500ms per item
- Download speed: Varies by file size
- Processing rate: 10-50 items per minute

## Integration

The Archive indexer integrates with:
- Master catalog system
- Cross-source deduplication
- Unified progress tracking
- Standard metadata format
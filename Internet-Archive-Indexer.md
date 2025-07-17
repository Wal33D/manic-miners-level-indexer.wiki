# Internet Archive Indexer

The Internet Archive Indexer is a component of the Manic Miners Level Indexer that fetches and catalogs levels from the Internet Archive's extensive collection of Manic Miners community content.

## Overview

This indexer uses the Internet Archive's advanced search API to discover and download Manic Miners levels. It features:

- Advanced search query support
- Streaming downloads for large collections
- Parallel processing with configurable concurrency
- ZIP file extraction and .dat file detection
- Comprehensive metadata extraction
- Resume capability for interrupted downloads

## Configuration

Configure the Archive indexer in your `config.json`:

```json
{
  "sources": {
    "archive": {
      "enabled": true,
      "baseUrl": "https://archive.org/advancedsearch.php",
      "searchQuery": "manic miners levels OR rock raiders levels",
      "maxConcurrentDownloads": 3,
      "downloadTimeoutMs": 300000
    }
  }
}
```

### Configuration Options

- `enabled`: Whether to run the Archive indexer
- `baseUrl`: Internet Archive search API endpoint
- `searchQuery`: Search query for finding levels (default: "manic miners levels OR rock raiders levels")
- `maxConcurrentDownloads`: Number of simultaneous downloads (default: 3)
- `downloadTimeoutMs`: Download timeout in milliseconds (default: 300000 / 5 minutes)

## Usage

```bash
# Run only Archive indexing
npm run index:archive
```

## How It Works

### Version 2 Architecture (ImprovedArchiveIndexerV2)

The latest version uses an improved streaming architecture:

1. **Search Phase**: Queries the Internet Archive API for matching items (fetches ALL results)
2. **Metadata Fetching**: Retrieves detailed metadata for each item
3. **Download Management**: Streams downloads with progress tracking
4. **ZIP Processing**: Extracts .dat files from downloaded archives
5. **Cataloging**: Creates catalog entries with full metadata
6. **State Management**: Maintains state for resume capability

**Note**: The indexer automatically fetches ALL search results without any page limits, ensuring a complete catalog.

### Key Components

- **MetadataFetcher**: Handles API queries and metadata retrieval
- **DownloadManager**: Manages concurrent downloads with progress tracking
- **StateManager**: Persists indexer state for resume capability

## Search Queries

The indexer supports complex search queries:

```
# Basic search
"manic miners levels"

# Boolean operators
"manic miners" AND (levels OR maps)

# Exclude terms
"rock raiders" NOT demo

# Field-specific search
creator:"username" AND title:"custom levels"
```

## Output Structure

```
output/
├── levels/
│   ├── [level-id]/
│   │   ├── catalog.json
│   │   ├── [level-name].dat
│   │   └── README.txt (if included)
├── archive_state.json
└── catalog_index.json
```

## API Reference

```typescript
class ImprovedArchiveIndexerV2 {
  constructor(config: ArchiveConfig, outputDir: string)
  
  async indexArchive(
    progressCallback?: (progress: IndexerProgress) => void
  ): Promise<IndexerResult>
}
```

### Progress Callback

The progress callback receives updates during different phases:

```typescript
interface IndexerProgress {
  phase: 'searching' | 'fetching' | 'downloading' | 'processing'
  current: number
  total: number
  message: string
  itemName?: string
  downloadProgress?: number
}
```

## Performance Optimization

### Streaming Downloads

Version 2 uses streaming to handle large files efficiently:
- No full file buffering in memory
- Progress updates during download
- Automatic retry on failure

### Concurrent Processing

- Configurable concurrent downloads (default: 3)
- Parallel metadata fetching
- Queue-based processing to prevent overwhelming the API

## Troubleshooting

### Common Issues

1. **Rate Limiting**: The Archive may rate limit requests. Reduce `maxConcurrentDownloads` if you see 429 errors
2. **Large Files**: Some collections contain very large ZIP files. Increase `downloadTimeoutMs` if downloads timeout
3. **Corrupted ZIPs**: The indexer will skip corrupted archives and continue processing
4. **Network Interruptions**: Use the resume capability by re-running the indexer

### Resume Capability

The indexer saves state in `archive_state.json`:
- Tracks completed items
- Allows resuming after interruption
- Delete this file to force a full re-index

### Debug Logging

Enable debug logs to see detailed operation:
```typescript
logger.debug(`Downloading ${item.identifier}...`);
```

## Metadata Preservation

The indexer preserves comprehensive metadata:
- Original title and description
- Creator/uploader information
- Upload date and modification times
- Collection and subject tags
- File sizes and formats
- Original Archive.org item URL

## Best Practices

1. **Start Small**: Test with a specific search query first
2. **Monitor Progress**: Use the progress callback for status updates
3. **Handle Errors**: Check the `errors` array in the result
4. **Respect Rate Limits**: Don't set concurrent downloads too high
5. **Verify Downloads**: Check file hashes match expected values
# Internet Archive Indexer

The Internet Archive Indexer is a component of the Manic Miners Level Indexer that fetches and catalogs levels from the Internet Archive.

## Overview

This indexer scrapes the Internet Archive for Manic Miners level collections and automatically downloads and catalogs them.

## Configuration

Configure the Archive indexer in your `config.json`:

```json
{
  "sources": {
    "archive": {
      "enabled": true,
      "collectionId": "softwarelibrary_game_levels",
      "itemCount": 50
    }
  }
}
```

## Usage

```bash
# Run only Archive indexing
npm run index:archive

# Test Archive functionality
npm run test:archive
```

## Details

*Documentation in progress - more details coming soon*
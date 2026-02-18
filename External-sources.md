# External Sources

Yamata Launcher supports external sources that allow users to extend the application with custom content providers.

There are two types of external sources:

- Game Catalog Sources – Provide lists of games and metadata.
- Download Sources – Provide download links for games or ROMs.

Both source types use JSON files and can be hosted locally or remotely.

---

# Game Catalog Sources

Game Catalog Sources define a collection of games that Yamata can display in the catalog. These sources provide metadata such as title, platform, images, and optional additional information.

## Structure

```json
{
  "id": "my-catalog",
  "name": "My Catalog",
  "description": "Custom catalog example",
  "version": 1,
  "games": [
    {
      "id": "game-001",
      "title": "Example Game",
      "platform": "windows",
      "vendor": "PC",
      "description": "Game description",
      "releaseYear": 2020,
      "genres": ["Action", "Adventure"],
      "images": {
        "cover": "https://example.com/cover.jpg",
        "background": "https://example.com/background.jpg"
      },
      "metadata": {
        "playtime": 10,
        "developer": "Studio Name",
        "publisher": "Publisher Name"
      }
    }
  ]
} 
```

Field | Type | Required | Description
-- | -- | -- | --
id | string | Yes | Unique identifier for the catalog
name | string | Yes | Display name
description | string | No | Optional description
version | number | Yes | Schema or content version
games | array | Yes | List of games


# Download Sources

Download Sources provide download links for specific games or ROMs. These sources can support multiple protocols and hosters.
A Download Source is matched to a game using identifiers such as title, platform, or custom mapping.

## Structure

```json
{
  "id": "my-download-source",
  "name": "Example Downloads",
  "version": 1,
  "games": [
    {
      "gameId": "game-001",
      "platform": "windows",
      "files": [
        {
          "name": "Example Game Installer",
          "size": 2048000000,
          "format": "zip",
          "urls": [
            {
              "type": "http",
              "url": "https://example.com/file.zip"
            },
            {
              "type": "torrent",
              "url": "magnet:?xt=urn:btih:..."
            }
          ]
        }
      ]
    }
  ]
} 
```
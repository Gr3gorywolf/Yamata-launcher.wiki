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

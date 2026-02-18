# External Sources

Yamata Launcher supports external sources that allow users to extend the application with custom content providers, By default Yamata doesn't come with any external source, you have to build the sources by yourself following the detailed structure

There are two types of external sources:

- Game Catalog Sources – Provide lists of games and metadata.
- Download Sources – Provide download links for games or ROMs.

Both source types use JSON files and should be hosted on a place that the launcher can easily download such as a public github repo or a personal http server.

---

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
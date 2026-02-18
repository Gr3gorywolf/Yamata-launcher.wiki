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
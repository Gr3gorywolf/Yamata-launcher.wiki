
Download Sources provide the actual downloadable files for games or ROMs. These sources are matched against games from the catalog using the game title and console.

Download sources are stackable, meaning you can have multiple download sources for the same system or even for the same game. Yamata will aggregate all matching downloads and present them together.

To create a download source, you must host a JSON file on an accessible HTTP endpoint. This can be a public GitHub repository exposing the raw file URL, a static hosting service, or any server that returns valid JSON.

The JSON structure of a download source is the following.

---

## Structure

```json
{
  "title": "Download source title",
  "description": "Description"
  "passwords": [
    "pass1",
    "pass2"
  ],
  "downloads": [
    {
      "fileSize": "120KiB",
      "uris": [
        "magnet:?xt=urn:btih:12345678990",
        "https://server.com/game",
        "https://gofile.io/d/123456",
        "https://www.mediafire.com/file/game.zip/file"
      ],
      "isExtraContent":false,
      "title": "Test game",
      "filePath": "",
      "donationUrl":"<Source site download url>",
      "requiresAuth":false
      "fileIndex": 2960,
      "uploadDate": "2025-12-14T02:42:17.212Z",
      "console": "test"
    }
  ]
}
```
## Root Object
Field | Type | Required | Description
-- | -- | -- | --
title | string | Yes | Human-readable name of the download source. This should uniquely identify the provider
description | string | No | Description used for the user facing to let them know what is the download source about
passwords | array<string> | No | List of archive passwords that will be automatically used during extraction if required
downloads | array<Download> | Yes | List of downloadable game entries provided by this source

## Download Object
Field | Type | Required | Description
-- | -- | -- | --
title | string | Yes | Game title used for matching against catalog entries
console | string | Yes | Console slug the game belongs to. Must match the catalog console slug or the download will not be matched, also, make sure that the console is one of the specified on [This file](https://github.com/Gr3gorywolf/Yamata-launcher/blob/master/lib/constants/console_constants.dart) or on a existing third party source
uris | array<string> | Yes | List of download locations. Can include HTTP links, magnet links,a torrent file path (the file must end with .torrent), or other supported protocols, also third party sources file url, such as gofile, mediafire and so on, this is the [list of supported hosters](https://github.com/Gr3gorywolf/Yamata-launcher/tree/master/lib/services/scrapers/hosters), If there's more than 1 url, an ui on the application will be shown so the user can select what option he wants
isExtraContent | boolean | No | Used to specify if the file its a dlc or a base game
requiresAuth | boolean | No | Show a chip on the app indicating that the source needs to have site cookies setup
donationUrl | string | No | Shows a donation banner on the download confirm dialog, this is important since this helps the download providers to grow
fileSize | string | No | Human-readable file size (for example: 120KiB, 2.4GB)
filePath | string | No | If the specified uri its a torrent that contains a folder with multiple files you must specify what is the file inside that folder by the path starting from the folder root ex. /gamesfolder1/file.gba
fileIndex | number | No | Internal index or identifier from the source provider. If you know the index of the file inside the torrent folder this will also be used for accuracy
uploadDate | string (ISO 8601) | No | Upload date of the file in ISO 8601 format

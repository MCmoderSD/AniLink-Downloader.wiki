# AniLink-Downloader

AniLink-Downloader downloads and unpacks media from single or multipart archives (mostly `.rar`, which may be password
protected), and runs as one Docker container with a web page. Paste the hoster links of a season, an episode or a
film, and it

- creates the direct download links with [Debrid-Link](https://debrid-link.com/premium),
- downloads the archive parts (several at a time, with live progress),
- unpacks them with 7-Zip, trying your default passwords before it asks you,
- renames the video (and its `.nfo` and `info.txt`) after the episode or the film and puts them into a folder named after the show.

Everything stays local: there is no account, no login and no database. 7-Zip is part of the image, so Docker is the
only thing you have to install. The web page is laid out for a phone as well as for a desktop, so you can follow and
manage the downloads from your phone, too. Decoding a DLC file is the one exception to everything staying local: its
key part is sent to the JDownloader key service.

New here? The [README](https://github.com/MCmoderSD/AniLink-Downloader#quick-start) has the quick start.

## Pages

| Page                                           | What it covers                                                                  |
| ---------------------------------------------- | ------------------------------------------------------------------------------- |
| [Installation](Installation)                   | Requirements, the published image, building the image yourself.                 |
| [Configuration](Configuration)                 | `.env`, the compose file, the port and the downloads folder.                    |
| [How it works](How-it-works)                   | The stages every episode goes through, and the rules that follow from them.     |
| [Usage](Usage)                                 | The Downloads page, starting a download, what ends up on disk, passwords.       |
| [Running the container](Running-the-container) | Start, stop, restart, update, the log.                                          |
| [Troubleshooting](Troubleshooting)             | What the common messages mean and what to do.                                   |
| [HTTP API](HTTP-API)                           | The JSON API behind the web page, and the health checks.                        |
| [Development](Development)                     | Running from source, what is where, releasing.                                  |

## Additional tools
Some websites use URL shorteners or redirection services, which makes it hard to get the direct hoster links.
- [AniLink-Skipper](https://www.GitHub.com/MCmoderSD/AniLink-Skipper) skips those redirects
  ([Chrome Web Store](https://chromewebstore.google.com/detail/anilink-skipper/cohhlekeocnodlohgbfhkmhpjjpccpkb)).
- [TabScraper](https://www.GitHub.com/MCmoderSD/TabScraper) collects the links of all open tabs, filtered by a regex
  ([Chrome Web Store](https://chromewebstore.google.com/detail/tab-scraper/ahdhhonppgdiglmppkcjckijelfdalho)).
  For example, to keep only RapidGator archive links: `^https://rapidgator.net/file/.+.(?:part\d+.)?rar(?:.html)?$`

## Disclaimer
This project **does not promote or endorse piracy**. Please only use it with legally obtained, licensed, or
copyright-free content. The web page has no authentication: **do not expose port 8080 to the internet**. The full
text is in the [README](https://github.com/MCmoderSD/AniLink-Downloader#disclaimer).

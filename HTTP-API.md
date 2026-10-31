# HTTP API and health checks

The web page talks to a JSON API that you can use for scripts as well. It has no authentication either, so the warning
in the [README](https://github.com/MCmoderSD/AniLink-Downloader#disclaimer) applies: do not expose port 8080 to the
internet.

| Request                                    | Purpose                                                           |
| ------------------------------------------ | ----------------------------------------------------------------- |
| `GET /api/config`                          | Limits, the number of default passwords and the downloads folder. |
| `POST /api/downloads/analyze`              | Checks a list of links, as the form does while you type.          |
| `POST /api/downloads`                      | Starts a download.                                                |
| `GET /api/downloads`                       | Lists all downloads.                                              |
| `GET /api/downloads/{id}`                  | One download with all its episodes and parts.                     |
| `POST /api/downloads/{id}/pause`           | Pauses it (`/resume` resumes it).                                 |
| `POST /api/downloads/{id}/cancel`          | Cancels it (`/retry` starts failed or canceled episodes again).   |
| `POST /api/downloads/{id}/password`        | Sends a password for the waiting episodes.                        |
| `POST /api/downloads/{id}/items/{n}/pause` | Pauses episode `n` (`/resume`, `/cancel` and `/retry` too).       |
| `DELETE /api/downloads/{id}/items/{n}`     | Removes episode `n` from the download. Files on disk stay.        |
| `DELETE /api/downloads/{id}`               | Removes it from the list. Files on disk stay.                     |
| `GET /api/downloads/stream`                | Server-Sent Events: `job`, `notice` and `removed` messages.       |
| `GET /health/live`                         | The process answers.                                              |
| `GET /health/ready`                        | The downloads folder is writable and 7-Zip works.                 |
| `GET /health`                              | All checks.                                                       |

A download is started like this:
```bash
curl -X POST http://localhost:8080/api/downloads -H "Content-Type: application/json" \
  -d '{"name": "Frieren", "kind": "Season", "season": 1, "format": null, "password": null, "links": "https://…\nhttps://…"}'
```
The container calls `/health/live` itself every 30 seconds, and that is what `healthy` in `docker compose ps` means.

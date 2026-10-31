# Running the container

| Task                                                      | Command                                            |
| --------------------------------------------------------- | -------------------------------------------------- |
| Start, or update to the newest published image            | `docker compose up -d`                             |
| Follow the log                                            | `docker compose logs -f`                           |
| See whether it is healthy                                 | `docker compose ps`                                |
| Restart                                                   | `docker compose restart`                           |
| Stop and start again later                                | `docker compose stop`, then `docker compose start` |
| Remove the container and the network (the downloads stay) | `docker compose down`                              |

Unfinished downloads carry on after every one of these (see [Restarts](Usage#restarts)). The files in `./downloads`
are never removed by Docker Compose; to get rid of a download, delete its folder.

If you built the image yourself, see the warning in [Installation](Installation#b-build-the-image-yourself) before you
run a plain `docker compose up -d`.

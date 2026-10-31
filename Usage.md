# Usage

## The Downloads page
Every download is a card with its name, the number of episodes, a status (*Running*, *Paused*, *Password needed*,
*Failed*, *Canceled* or *Done*), a bar for the Debrid-Link creation and a bar for the download (size, speed and time
left). Below them are the folder it is saved to and the buttons:

| Button         | Shown when                         | What it does                                                           |
| -------------- | ---------------------------------- | ---------------------------------------------------------------------- |
| Enter password | an episode waits for a password    | Asks for it and tries it on every waiting episode.                     |
| Retry          | an episode failed or was canceled  | Starts those episodes again. Parts that arrived are kept.              |
| Pause          | the download is running            | Stops requests, downloads and unpacking. What arrived stays on disk.   |
| Resume         | the download is paused             | Carries on from there. An unpacking starts over.                       |
| Cancel         | running, paused or password needed | Ends the download for good, after asking. Files on disk stay.          |
| Remove         | always                             | Drops it from the list after asking (stops it if it runs). Files stay. |
| Show details   | always                             | Opens a row per episode, its parts and the activity log.               |

**Show details** lists every episode with its own bar and stage. A click on *N parts* shows the files of that episode
with their state (*Waiting for link*, *Creating link*, *Link ready*, *Downloading*, *Downloaded* or *Failed*) and how
much has arrived. Below the episodes, the activity log keeps the latest messages. Finished files and problems also
show up as notes in the corner. If the server cannot be reached, an amber strip under the top bar says so on every page.

With more than one episode, every row also has its own buttons: **Retry**, **Pause** or **Resume**, **Cancel** and
**Remove**, as far as they apply to its state. They act on that one episode, and the rest of the download carries on.
**Cancel** and **Remove** ask first. **Resume** on the card also carries on an episode that was paused on its own.
Removing the last episode removes the whole download. Finished files stay on disk.

## Starting a download
**New download** takes:

| Field         | Applies to | What to enter                                                                            |
| ------------- | ---------- | ---------------------------------------------------------------------------------------- |
| Type          | both       | *Season* for several episodes, *Movie* for one release (a single episode counts as one). |
| Name          | both       | Becomes the folder, and the file name of a film.                                         |
| Season format | Season     | The text in front of the episode number, e.g. `Frieren.S01E`. Found automatically.       |
| Season        | Season     | The number of the folder (`01`). Read from the format, editable.                         |
| Links         | both       | One per line, in any order.                                                              |
| Password      | both       | Optional. Tried before the default passwords.                                            |

While you type, the page checks the links and shows which episodes and parts it found before you start. Only `http`
and `https` links count. Duplicates and empty lines are dropped, and `.html` at the end of a link is not part of the
file name. The part number comes from `part1`, `part01` or an old-style ending such as `.r00`. For a *Season* with a
format, the number after it decides which episode a link belongs to. A *Movie* puts all links into one release.

A download only starts when every link can be assigned. If one cannot, the page says which. It also refuses a second
download into a folder that is still being filled.

Limits that keep names inside what file systems allow:

| Field         | Limit                | Why                                                                                    |
| ------------- | -------------------- | -------------------------------------------------------------------------------------- |
| Name          | 251 bytes in UTF-8   | A file name may have 255 bytes, and `.mkv` or `.nfo` needs 4 of them.                  |
| Season format | 255 characters       | The length of a file name.                                                             |
| Links         | 1,000,000 characters | About 7,700 links of the usual length (960 episodes with 8 parts). Split larger lists. |
| Password      | 127 characters       | The longest password RAR allows.                                                       |

Plain letters are one byte each, accented ones two, and most Japanese characters three. The page counts for you and
warns before you start.

## What ends up on disk
A season goes into `Name/Season`, with the season as two digits:
```
downloads/
└── Frieren/
    └── 01/
        ├── 1.mkv             ← episode 1
        ├── 1.nfo
        ├── 2.mkv
        ├── Downloads.txt     ← all links, in order
        ├── .anilink.json     ← the state, until everything is done
        ├── archives/         ← removed again when everything succeeded
        └── output/           ← removed again when it is empty
```
A film goes directly into a folder of its own and is named after the film:
```
downloads/
└── Some Film/
    ├── Some Film.mkv
    ├── Some Film.nfo
    └── Downloads.txt
```
Inside `archives/` and `output/`, a season has a folder per episode (`1`, `2`, …), a film has its files right there.
Characters that file systems do not allow (`\ / : * ? " < > |`) become `-` in the folder name. Each archive must hold
exactly one `.mkv` or `.mp4`; its `.nfo` is taken along when there is one, and files ending in `.md5`, `.download`,
`.url` or `.uri` are deleted without a notice. If anything else is left in `output/`, or an episode failed, `archives/`
and `output/` are kept, so nothing is lost with them.

## Passwords
For every archive, the passwords are tried in this order: the one that already worked for the download, the ones you
typed (the latest first), then the defaults from `.env`. Only if none of them opens the archive, the download shows
**Enter password**, and the unpacking is tried again with what you enter. A password that worked is remembered for the
rest of that download.

## Restarts
The state of every unfinished download is kept in a `.anilink.json` next to its files, including the links Debrid-Link
created. After a restart, the container carries on where it was: finished parts are not fetched again, half
downloaded ones are continued, and no link is asked for twice. Progress is written to that file every two seconds and
when the container stops, so after a crash at most the last two seconds are done again.
A paused download stays paused until you resume it.

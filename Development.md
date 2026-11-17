# Development

| Part     | Address               | Needs                                                             |
| -------- | --------------------- | ----------------------------------------------------------------- |
| Backend  | http://localhost:5000 | The .NET 11 SDK and an installed [7-Zip](https://www.7-zip.org/). |
| Frontend | http://localhost:4200 | Node 26. Forwards `/api` and `/health` to the backend.            |

Both ports are fixed: the backend gets 5000 from `backend/AniLink.Api/Properties/launchSettings.json`, the frontend
uses 4200, and `frontend/proxy.conf.json` points at 5000. On macOS, the AirPlay Receiver can occupy port 5000; switch
it off in the system settings, or change the port in those two files.

```bash
# Backend, on http://localhost:5000
cd backend/AniLink.Api
dotnet run
```
Put the API key into `backend/AniLink.Api/appsettings.Local.json` (git-ignored; environment variables such as
`Debrid_ApiKey` work too):
```json
{
  "DebridLink": { "ApiKey": "your-api-key" },
  "Archive": { "Passwords": [ "www.example.org" ] }
}
```
In development, downloads go to `downloads/` in the repository, and 7-Zip is expected at
`C:\Program Files\7-Zip\7z.exe`. On Linux and macOS, set `Archive:SevenZipPath` to `7zz` or `7z`.

```bash
# Frontend, on http://localhost:4200 (forwards /api to the backend)
cd frontend
npm ci
npm start
```
`npm run build` is the check that the frontend compiles. It also writes a `.br` and a `.gz` file next to every text
file of the build (`frontend/scripts/precompress.mjs`), compressed once at the highest level, and the backend serves
them to a browser that accepts them. With `ng build` alone, the backend sends the plain files and compresses them on the
fly at a low level. `dotnet build backend/AniLink.slnx` is the check for the backend, and `docker compose build` the one
for the image.

## What is where

| Folder or file         | Contents                                                             |
| ---------------------- | -------------------------------------------------------------------- |
| `backend/AniLink.Api/` | The .NET API: controllers call services, services call repositories. |
| `frontend/`            | The Angular web page (Angular Material, signals).                    |
| `frontend/scripts/`    | Compresses the build once for the server; `npm run build` runs it.   |
| `Dockerfile`           | Builds both and bundles 7-Zip into one image.                        |
| `docker-compose.yaml`  | How the container is started.                                        |
| `.env.example`         | The template for `.env`.                                             |

## Releasing
The version lives in three files that have to agree: `<Version>` in `backend/AniLink.Api/AniLink.Api.csproj`, and
`version` in `frontend/package.json` and `frontend/package-lock.json`. `npm version X.Y.Z --no-git-tag-version` in
`frontend/` sets the last two. The workflow reads all three and stops if they differ.

To release, raise the version in all three and merge that change into the default branch (`master`). Then tag the
newest commit of that branch with the version, without a `v` in front, and push the tag. That is the merge commit of the
release, unless something was merged after it.
```bash
git switch master
git pull
git tag -a X.Y.Z -m "AniLink-Downloader X.Y.Z"
git push origin X.Y.Z
```
The tag starts GitHub Actions. It stops unless the tag is exactly the version in the files, the tagged commit is the
newest commit of the default branch and the version has not been released before. Then it publishes `X.Y.Z`, `X.Y`,
`X` and `latest`. Every push to the default branch publishes `edge` and nothing else. A pre-release such as
`X.Y.Z-rc.1` gets only its own tag.

A version is released only once: if the image `X.Y.Z` is on Docker Hub, a run for that version stops, whatever the tag
points to. If a run stops before anything is published, fix the cause and use **Re-run failed jobs**, or delete the tag
with `git push origin --delete X.Y.Z` and tag the newest commit again. Once the images are out, raise the version for
the next fix.

## The Docker Hub overview
The page of the image on Docker Hub shows `OVERVIEW.md` from the root of the repository. The workflow **Docker Hub
Overview** sets it: a push to the default branch that changes `OVERVIEW.md` publishes the file, and **Run workflow** on
the Actions tab does the same by hand (on the default branch only). It uses the action
[peter-evans/dockerhub-description](https://github.com/peter-evans/dockerhub-description), pinned to an exact version
that Dependabot raises like the other actions, with the repository variable `DOCKERHUB_USERNAME` and the secret
`DOCKERHUB_TOKEN`, the same ones the release uses. Docker Hub takes at most 25,000 bytes: the action cuts a longer file
and says so in the log. If Docker Hub answers 401 or 403, the token may not change the description: give it the scope
Read, Write and Delete.

The short line under the title on Docker Hub is not part of this. Change it on Docker Hub itself. The tag table in
`OVERVIEW.md` names the newest release (`3.3` and `3.3.0` at the moment), so a release changes it together with the
version. It is published when that change is merged, a few minutes before the tag creates the images.

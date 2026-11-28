# File areas

File areas are folders of files that callers browse, download from and upload to, as on the
file bases of old boards. A file area keeps its files in a store: a folder on this machine, or an
S3 bucket. Callers move files through the board's web listener. In the web terminal, the page
downloads the file or opens a file picker. On telnet, SSH and rlogin, the caller gets a link to
open in a browser.

Source: [packages/framework/src/Files/](../packages/framework/src/Files/) (stores, links,
transfers) and the board kit's `FileList`, `FileUpload`, `FileNewScan`, `FileAreaSelect` and
`SysopFiles` modules with the `FileArea`, `FileEntry` and `FileDownload` models.

- [What callers see](#what-callers-see)
- [How a file gets to the caller](#how-a-file-gets-to-the-caller)
- [Limits](#limits)
- [Stores](#stores)
- [Create file areas](#create-file-areas)
- [Approve uploads](#approve-uploads)
- [Behind a reverse proxy](#behind-a-reverse-proxy)
- [Send and receive files from your own module](#send-and-receive-files-from-your-own-module)
- [Reference: settings](#reference-settings)
- [Reference: HTTP routes](#reference-http-routes)

## What callers see

**T** on the main menu opens the `files` menu:

| Key | Option | Module |
|---|---|---|
| `L` | List files | `FileList`: the files in the current area, newest first |
| `N` | New files since last scan | `FileNewScan`: files added since the caller last ran it, across every area they can list |
| `U` | Upload a file (`SL20`) | `FileUpload` |
| `A` | Change area | `FileAreaSelect` |
| `Q` | Back to main | |

In a file list, **Enter** opens a file's details (size, uploader, date, downloads, SHA-256 and
its description), **D** downloads the highlighted file and **U** uploads one. The bottom line shows
what the caller has downloaded today against their limits.

An upload is described by the `FILE_ID.DIZ` inside it when it is a `.zip` that has one: up to
ten lines of 45 columns, read as CP437. Otherwise the board asks for a one-line description.

`|FA` shows the current file area and `|TF` the number of files; the files menu title uses
`Files · |FA`. See [art](art.md#board-codes).

## How a file gets to the caller

Every transfer goes through the web listener, so file areas need it on (`WEB_ADDRESS`; see
[transports](transports.md#listeners-and-addresses)). With it off, file lists still work, and
downloads and uploads say the listener is off.

| Caller on | Download | Upload |
|---|---|---|
| The web terminal | The board sends the page a `download` message; the page saves the file and shows a panel with a **Save file** button | The board sends an `upload` message; the page opens a panel with a file picker and a drop zone, and shows progress |
| Telnet, SSH, rlogin | The board prints a link. Terminals that report an xterm-like type get a clickable OSC 8 link | The board prints a link to an upload page with the same picker |

A link is a random 32-character token. It works for `FilesConfig::$linkMinutes` (15). A download
link can be opened again until it expires, and counts as one download, recorded the first time
it is fetched. An upload link takes one file.

While an upload link is open, the board shows progress and waits. **Esc** stops waiting, and the
page's **Cancel** button sends Esc for the caller. The board checks an upload in this order:

1. The name is cleaned to letters, digits, `.`, `_` and `-`, at most 64 characters.
2. The extension is one the area takes.
3. The size the browser announced is within the limit, and so is every byte that arrives.
4. The area has no file with the same name or the same SHA-256.
5. The scan command, if set, accepts it.
6. The board stores it. Unless the uploader is a sysop, it waits for approval while
   `FilesConfig::$validateUploads` is on.

## Limits

Downloads are checked when the caller asks for the file. Sysops have no limits.

| Limit | Default | Setting |
|---|---|---|
| Files per caller per day | 20 | `FILES_DAILY_FILES` (`0` = none) |
| Bytes per caller per day | 50 MB | `FILES_DAILY_MB` (`0` = none) |
| Ratio: bytes a caller may download for each byte they uploaded | off | `FILES_RATIO`, e.g. `3` for 1:3 |
| Bytes a caller may download before the ratio applies | 5 MB | `FILES_RATIO_FREE_MB` |
| Largest upload | 10 MB | `FILES_MAX_UPLOAD_MB`, or `maxUploadBytes` on the area |
| Upload types | archives, text, art, images, tracker music (below) | `FILES_EXTENSIONS`, or `extensions` on the area |

The stock extensions are `zip 7z rar arj lha lzh gz tgz txt nfo diz ans asc utf8ans pipe xb pdf
png gif jpg jpeg mod xm s3m it mid sid`. `FILES_EXTENSIONS=*` takes any type.

Approved uploads count toward the uploader's ratio. Downloads are counted in `file_downloads`, and
"today" starts at midnight on the board's clock.

## Stores

A file area names a store, and its `folder` is a path inside it. Two stores come configured in
[files.config.php](../packages/framework/kits/board/app/Config/files.config.php):

| Store | What it is | Configure with |
|---|---|---|
| `local` | `storage/files/` on this machine | `FILES_ROOT` |
| `s3` | an S3 bucket, defined only when `FILES_S3_BUCKET` is set | `FILES_S3_*`, below |

`LocalStore` keeps every path inside its root. It refuses `..`, absolute paths and control
characters, and it refuses a symlink that leads out of the root. Files go through the board when
downloaded.

`S3Store` talks to AWS S3, or to any S3-compatible service through `FILES_S3_ENDPOINT`. It signs
requests with Signature Version 4 and uses Amp's HTTP client, so a transfer never stalls other
callers. Downloads redirect the browser to a presigned URL that is valid for five minutes, so the
bytes don't pass through the board. Uploads arrive at the board first, so it can check them, and
then go to the bucket.

```ini
# AWS
FILES_S3_BUCKET=my-board-files
FILES_S3_REGION=eu-north-1
FILES_S3_KEY=AKIA…
FILES_S3_SECRET=…

# Cloudflare R2: same, plus the account endpoint and region "auto"
FILES_S3_ENDPOINT=https://<account>.r2.cloudflarestorage.com
FILES_S3_REGION=auto
```

With an endpoint, the bucket goes in the path (`<endpoint>/<bucket>/<key>`); without one it goes
in the host name. `FILES_S3_PREFIX` puts every file under a folder inside the bucket.

More stores, or ones defined differently, go in the `stores` array of `files.config.php`. A store
is any class implementing [`FileStore`](../packages/framework/src/Files/Storage/FileStore.php):
`exists()`, `size()`, `put()`, `read()`, `delete()` and `temporaryUrl()`. It runs inside the
board's event loop, so its network calls must not block. Use an Amp client, as `S3Store` does.

## Create file areas

The seeder creates three areas:

| Key | Name | Who can list | Takes |
|---|---|---|---|
| `uploads` | Uploads | everyone | the stock extensions |
| `art` | ANSI Art | everyone | `ans asc utf8ans pipe xb zip png`; starts with the board's own screens from every installed theme |
| `sysop` | Sysop | `SY` | the stock extensions |

**N** on the sysop menu adds an area: a key, name, description, store, folder (defaults to the
key) and who may upload. A `FileArea` row has more fields than that prompt asks for. Set them in
a seeder or with SQL:

| Field | Default | Meaning |
|---|---|---|
| `store` | `local` | a store name from `FilesConfig::$stores` |
| `folder` | `''` | path inside the store; files are at `<folder>/<name>` |
| `acsList` | null (everyone) | who sees the area and its files |
| `acsDownload` | null (everyone who can list it) | who may download |
| `acsUpload` | null | who may upload; the seeder and the sysop prompt set `SL20` |
| `maxUploadBytes` | null (`FILES_MAX_UPLOAD_MB`) | the largest upload in this area |
| `extensions` | null (`FILES_EXTENSIONS`) | comma-separated, e.g. `zip,ans` |

Putting a file into a store by other means does not list it. A file is listed when it has a
`file_entries` row.

## Approve uploads

**F** on the sysop menu lists uploads waiting for approval. **A** approves the highlighted one,
**X** deletes it from the store and the list after a confirmation, and **Enter** shows its
details with the same keys. Turn approval off with `FILES_VALIDATE_UPLOADS=false`.

`FILES_SCAN_COMMAND` runs a virus scanner on every upload before it is stored. `{file}` is
replaced by the path of the uploaded file. A non-zero exit refuses the file, and so does a
scanner that can't run:

```ini
FILES_SCAN_COMMAND=clamdscan --no-summary --fdpass {file}
```

## Behind a reverse proxy

Links are built from `WEB_PUBLIC_URL`, which defaults to `http://<BBS_HOSTNAME>:<web port>`. Behind
a proxy, set it to the address callers use, and send `/files/` to the board along with `/ws`. With
nginx:

```nginx
location /files/ {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    client_max_body_size 12m;       # a little above FILES_MAX_UPLOAD_MB
    proxy_request_buffering off;    # stream uploads so the board shows progress
}
```

```ini
WEB_PUBLIC_URL=https://bbs.example.org
```

See [deployment](deployment.md#7-put-the-web-terminal-behind-a-reverse-proxy) for the rest of the
proxy setup.

## Send and receive files from your own module

[`FileTransfer`](../packages/framework/src/Files/FileTransfer.php) is the part the file modules use.
It works the same on every transport:

```php
use Carrier\Files\FilesConfig;
use Carrier\Files\FileTransfer;
use Carrier\Files\UploadRules;

final class Rumors extends Module
{
    public function __construct(
        private readonly FileTransfer $transfer,
        private readonly FilesConfig $files,
    ) {
    }

    public function handle(Session $session, Terminal $terminal): void
    {
        // Offer a file. The closure runs when the browser fetches it.
        $store = $this->files->store('local');
        $this->transfer->send(
            $session,
            $terminal,
            $store,
            'rumors/archive.txt',
            'rumors.txt',
            $store->size('rumors/archive.txt') ?? 0,
            static function (): void {
                // count the download
            },
        );

        // Ask for one: null when the caller cancels, or the upload is refused or expires.
        $file = $this->transfer->receive(
            $session,
            $terminal,
            new UploadRules(maxBytes: 65_536, extensions: ['txt'], label: 'the rumor mill'),
        );

        if ($file !== null) {
            $store->put('rumors/' . $file->name, $file->path);
            $file->discard();
        }
    }
}
```

`receive()` returns an [`UploadedFile`](../packages/framework/src/Files/UploadedFile.php) with
`name`, `path` (a temporary file), `size`, `sha256` and `mime`. Store it, then call `discard()`.

## Reference: settings

`Carrier\Files\FilesConfig`, in [FilesConfig.php](../packages/framework/src/Files/FilesConfig.php),
filled from the environment by
[files.config.php](../packages/framework/kits/board/app/Config/files.config.php):

| Field | Default | Env variable | Meaning |
|---|---|---|---|
| `stores` | `[]`; `local` is `storage/files` | `FILES_ROOT`, `FILES_S3_*` | stores by name |
| `publicUrl` | null: `http://<hostname>:<web port>` | `WEB_PUBLIC_URL` | the web listener as browsers reach it |
| `maxUploadBytes` | 10 MB | `FILES_MAX_UPLOAD_MB` | largest upload |
| `extensions` | the stock list above | `FILES_EXTENSIONS` (comma-separated, `*` for any) | upload types, lowercase |
| `dailyDownloadBytes` | 50 MB | `FILES_DAILY_MB` | per caller per day; `0` = no limit |
| `dailyDownloadFiles` | 20 | `FILES_DAILY_FILES` | per caller per day; `0` = no limit |
| `ratio` | 0 | `FILES_RATIO` | bytes downloadable per byte uploaded; `0` = off |
| `ratioFreeBytes` | 5 MB | `FILES_RATIO_FREE_MB` | download allowance before the ratio applies |
| `validateUploads` | `true` | `FILES_VALIDATE_UPLOADS` | uploads wait for a sysop |
| `scanCommand` | `[]` | `FILES_SCAN_COMMAND` (split on spaces) | scanner run on each upload |
| `linkMinutes` | 15 | `FILES_LINK_MINUTES` | how long a link works |

The `s3` store reads `FILES_S3_BUCKET`, `FILES_S3_REGION` (default `us-east-1`), `FILES_S3_KEY`,
`FILES_S3_SECRET`, `FILES_S3_ENDPOINT` and `FILES_S3_PREFIX`.

## Reference: HTTP routes

The web listener serves these for [`Transfers`](../packages/framework/src/Files/Transfers.php):

| Route | Answer |
|---|---|
| `GET /files/d/{token}` | the file as an attachment (`application/octet-stream`, `nosniff`), or a 302 to a presigned URL for S3; 404 once the link has expired |
| `GET /files/u/{token}` | the upload page |
| `POST /files/u/{token}?name=<file name>` | the file as the raw request body, with `Content-Length`. Answers JSON `{"ok": bool, "message": "…"}`: 200 received, 400 empty, unnamed or incomplete, 409 link already used, 410 cancelled on the board, 411 no length, 413 too large, 415 type not taken, 404 expired |

The web terminal's control messages are described in
[transports](transports.md#the-websocket-protocol).

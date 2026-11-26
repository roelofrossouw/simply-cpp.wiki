# Programs

Ready-to-use tools built on simply-cpp, each an apt package: install it and use it, no C++ needed.
Every one has `--help` (with a link back here), and the packages bring what they need.

```bash
curl -fsSL https://apt.roelof.co.za/setup.sh | sudo bash      # once, to add the repository
```

| Program | What it does | Install | Guide |
|---|---|---|---|
| **html2pdf** | Turns an HTML file into a PDF: headers and footers with page numbers, a table of contents, links and bookmarks, passwords, emoji | `sudo apt install html2pdf` | [HTML to PDF](HTML-to-PDF) |
| **sc** (PHP extension) | `SC\Html2Pdf`, `SC\svg_to_png()` and base64 in PHP, for php-fpm, Apache and the command line | `sudo apt install simply-cpp-phplib` | [PHP](PHP) |
| **yolo** | Finds objects in images, videos and folders of them with YOLO, as JSON | `sudo apt install yolo` | [AI](AI) |
| **process-id** | Reads identity documents from images, PDFs (page by page), Word documents and archives of them (ZIP, tar) and stores each face's embedding in the database, moving each file read to a done folder | `sudo apt install process-id` | [AI](AI) |
| **ai-api** | A service that reads identity documents, cards and faces from pictures sent over HTTP, with the models loaded once, on the GPU when there is one | `sudo apt install ai-api` | [AI](AI) |
| **sc-vnc-snapshot** | Takes one screenshot of a VNC server, such as an iDRAC console, as a PNG; the password from a file or the environment | `sudo apt install simply-cpp-vnc-snapshot-tools` | [sc-vnc-snapshot](Reference-sc-vnc-snapshot) |
| **svg2img** | Renders an SVG as a PNG, JPEG, WebP, BMP or TIFF | `sudo apt install simply-cpp-image` | [Images](Images) |
| **sc_pglib** (PostgreSQL extension) | base64, Redis, Excel workbooks and CSV files from SQL (`sc_xlsx`, `sc_read_xlsx`, `sc_csv`, `sc_read_csv`): `CREATE EXTENSION sc_pglib` | `sudo apt install simply-cpp-pglib` | (its README) |

## html2pdf

```bash
html2pdf invoice.html                                    # writes invoice.pdf next to it
html2pdf report.html report.pdf -H header.html -f footer.html -c site.css --toc 2
html2pdf card.html --size A5 --landscape -s 10 -l 10 -u https://www.example.com
html2pdf statement.html -w open -p admin                 # passwords: readers may only print
html2pdf letter.html --builtin-fonts                     # PDF's own Helvetica, Times, Courier: nothing embedded
curl -fsSL https://www.google.com | html2pdf -u https://www.google.com google.pdf   # a web page, piped in
generate-report | html2pdf - - > report.pdf              # stdin to stdout
```

With HTML piped in, a lone `OUTPUT.pdf` is enough; `-` as the input reads stdin and as the output writes
stdout. `-u` says where a piped page came from, so its images and stylesheets are found.

Margins are in mm (`--start` is the first page's top, 60 by default, room for a letterhead).
Headers and footers can show `#Page#`, `#ToPage#` and `#section#`; `<section>` in the content
starts a page and a table of contents entry. See [HTML to PDF](HTML-to-PDF) for what the HTML can
do.

## yolo

```bash
yolo photo.jpg                       # its detections, as JSON
yolo dashcam.mp4 --full              # a video's summary: each kind of object's frames and best moment
yolo /vms_files/today --recursive    # every image and video in a folder, by file name
yolo photo.jpg -m medium -c 50       # the medium model, only detections at least 50% sure
```

Finds objects with YOLO ([AI](AI)) and prints only JSON. One file gives a clean list of
detections, `[centre x %, centre y %, width %, height %, confidence %, type]` (COCO types:
0 person, 2 car, ...); a folder gives an object of them by file name. A video is looked at a
frame a second (`--every`) and gives each kind of object's surest detection, or with `--full` a
summary. `--model` is `nano` (the default) or `medium`; `--gpu` picks the GPU. In the `yolo` package.

## process-id

```bash
process-id                                  # the images, PDFs, .docx files and archives in the current folder
process-id -r /data/ids                     # and in its folders
process-id -r --done /data/archive /data/ids
```

Reads identity documents (sc-doc-classifier's `sc::doc_classifier::identity`: the ID or passport number, names and faces) from
JPEG, PNG, TIFF, BMP, WebP and PDF files, Word documents and archives of them, and stores each
face's embedding in `truckassist.id_embedding`. A PDF is read page by page, each page drawn at
216 dpi (sc-mupdf), as `scan.pdf#page 2`. A `.docx` is read picture by picture ([sc-office](Office)),
as `statement.docx#image1.png`. An archive ([sc-archive](Archive): `.zip`, `.tar`, `.tar.gz`/`.tgz`,
`.tar.bz2`, `.tar.xz`, `.tar.zst`) is read entry by entry, each image, PDF and Word document in it,
as `scans.zip#2026/front.jpg`; nothing is extracted, and archives inside archives and macOS's `._`
copies are skipped. Each file read moves into the done folder (`--done`, default `done` under the
input's folder), keeping its subfolders and never overwriting; one whose database insert fails stays
for the next run. `--recursive` skips every folder named like the done folder. The database comes
from `--server`, `--database`, `--user` or libpq's environment (`PGHOST`, `PGDATABASE`, ...). In the
`process-id` package, since 1.0.0 (AGPL-3.0, as it links MuPDF); until sc-ai 2.4.0 it was part of
`simply-cpp-ai`, without PDFs. Word documents and archives since 1.1.0.

With `--ai http://ai.example.com:8092 --ai-token FILE` (since 1.15.0) the pictures are read on [ai-api](#ai-api) instead of
locally. A program without a GPU or much memory then reads a page in a second or two. When the service can't be asked,
the input waits for another try, as it does when the database fails.

## ai-api

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" --data-binary @scan.jpg "http://ai.example.com:8092/identity?face_images=true"
```

The readings over HTTP: `POST /identity` (what `sc::doc_classifier::identity` reads, in the form `sc::doc_classifier::identity::from_json()` takes),
`/cards` (ID cards, licences and passport pages found and cut out) and `/faces`, each with the picture as the
request's body and a bearer token. Add `/health`, `/status` and `/metrics` for monitoring, and `/docs`. A few
workers, each with its own models, read the pictures. `[gpu] model_memory_limit_mb` keeps it to its share of a GPU
used by other programs too. The token goes in a root-only drop-in, `/etc/ai-api/ai-api.conf.d/50-token.conf`,
before `systemctl enable --now ai-api`. In the `ai-api` package (Ubuntu resolute), since 1.0.0.

## The sc PHP extension

```php
$pdf = new SC\Html2Pdf($html, ['header' => '<p>page #Page# of #ToPage#</p>', 'toc_page' => 2]);
header('Content-Type: application/pdf');
echo $pdf->output();
```

Installing enables it for every PHP SAPI and restarts php-fpm. Point your IDE at
`/usr/share/doc/simply-cpp-phplib/sc.stub.php` for autocompletion. Coming from the `rjr`
extension (`c_html2pdf`)? See [PHP: moving from rjr](PHP#moving-from-the-rjr-extension).

## svg2img

```bash
svg2img logo.svg                     # logo.png next to it, at the SVG's own size
svg2img logo.svg logo.jpg -W 800     # 800 wide, the aspect ratio kept
```

# PDF Archive Viewer
 
An intranet web app for browsing large archives of date-named PDFs on a Windows network share. Pick a category and a date range, then view any matching PDF in the browser.
 
## Features
 
- Search by category and date range, with sortable, paged results
- View PDFs in the browser
- Indexes the share in the background every 24 hours, and retries every 5 minutes if the share can't be reached
- If a folder can't be read during a rescan, keeps that folder's files from the last good scan
- Configured entirely in `appsettings.json`, so a new archive needs no code changes
- Serves files by looking up the category and date in the index, never by a path taken from the request, so users can't reach files outside the archive

<img width="1916" height="953" alt="image" src="https://github.com/user-attachments/assets/cbdd05fb-679d-4277-b8ef-8adba8eec388" />
<img width="1920" height="947" alt="image" src="https://github.com/user-attachments/assets/688ebbd7-27b0-4c8b-a48a-9ef9243bf389" />
<img width="1919" height="949" alt="image" src="https://github.com/user-attachments/assets/da35ec7b-1ed9-4c1d-b343-50b69f775f55" />

 
## Folder layout
 
```
ArchiveRootFolder/
├── Category1/
│   ├── 20240105.pdf
│   └── 20240106.pdf
└── Category2/
    └── 20240105.pdf
```
 
Each folder is a category. Each PDF is named by its date, in the format set by `Format`. Files that don't match the format are skipped and logged.
 
## Configuration
 
Settings live in `appsettings.json`:
 
| Setting | What it does |
|---|---|
| `ArchiveRootFolder` | Path to the archive, e.g. `//fileserver01/archive/` (required) |
| `Format` | Date format of the file names, default `yyyyMMdd` |
| `SiteTitle` | Title shown on the site |
| `SiteImage` | Header image in the top left |
| `FolderDisplayNames` | Friendly names for folders, e.g. `"NP1": "Newspaper 1"` |
| `Urls` | Address and port the site listens on, e.g. `http://*:5000` |
 
## Run it
 
Requires the .NET 8 SDK. The account running the app needs read access to the share.
 
```bash
dotnet run
```
 
Open `http://localhost:5000`. Other computers on the network can use `http://<server-ip>:5000`.
 
## How it works
 
- `BuildPDFIndex` is a background service that scans the share and builds an index of category → date → file.
- `PDFIndexStore` holds the current index. Each finished scan replaces it in one step, so a search never sees a half-built index.
- `PDFSearchService` answers category and date-range searches from the index.
- `/pdf/{category}/{yyyyMMdd}` returns the PDF for that day.
 
## Stack
 
C#, ASP.NET Core 8, Blazor Server, Blazor.Bootstrap, BlazorDateRangePicker

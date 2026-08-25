# Dataset Reviewer

Dataset Reviewer is a local-first browser workspace for reviewing YOLO-style
image datasets. It scans a folder on your Mac, previews annotations, identifies
missing or invalid labels, and lets you organize and edit the dataset without
uploading images to a server.

## Features

- Open a local dataset folder through the browser File System Access API.
- Review `train`, `valid`, and `test` images in grid or list view.
- Detect missing and invalid YOLO label rows.
- Filter by split, class, annotation status, or filename.
- Rename, merge, and remove classes while rewriting label files.
- Move images and labels to a recoverable `Deleted Images` folder.
- Edit, undo, reset, and save bounding-box annotations.
- Persist the selected folder handle locally for convenient reopening.

## Requirements

- Node.js and npm
- A browser with File System Access API support, such as a recent Chromium-based browser
- A dataset containing common image formats and YOLO `.txt` labels

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite, then choose **Open dataset**. On macOS,
the `Open Dataset Reviewer.command` launcher starts the same development server
and opens the browser automatically.

## Build and preview

```bash
npm run build
npm run preview
```

All dataset reads and writes happen in the browser against the folder you
explicitly choose. Review the requested file permissions before saving changes;
moving files or removing classes changes the local dataset on disk.

## License

No license has been declared for this repository yet.

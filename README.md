# Flame Finders Atlas

A one-page, terminal-style overview of the [flame-finders](https://github.com/janancy/flame-finders) project (NASA Space Apps 2026).

It shows seven panels:

1. **PSI graph**: the 26 NASA PSI investigations grouped by flight platform, sized by archive file count
2. **Files**: how the repo's files fit together
3. **Experimental tables**: the 25 CSV tables, sortable by rows or size
4. **app.py**: the Streamlit app and its five tabs
5. **PSI archive**: 41,882 archive files split by investigation
6. **Commits**: the project's commit history by author
7. **Stack**: how data flows from NASA PSI to S3, Lambda and Streamlit

## View it

Open `index.html` in a browser. No build step. It loads fonts from Google Fonts and needs no other network access.

To host it, turn on GitHub Pages for the `main` branch (Settings → Pages → Deploy from a branch → `main` / root).

## Data

The numbers are a snapshot taken on 2026-11-26 from the flame-finders repo (`investigations.json`, `file_index.csv`, `tables_index.csv` and the git log). They do not update on their own.

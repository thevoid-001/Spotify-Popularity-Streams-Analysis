# Spotify Popularity & Streams Analysis (Power BI)

> **Spotify keeps growing, but is popularity growing with it?**

A Power BI project that combines a Spotify tracks dataset (~90K distinct tracks, genres, audio features) with a most-streamed-songs dataset (streams, TikTok/YouTube/Shazam signals) to study what drives popularity: genre, audio features, artists, collaborations, explicit content and top-100 status.

The project is stored in the **Power BI Project (PBIP)** format, so the report and the semantic model are saved as plain-text files that work well with Git (readable diffs, branches, pull requests).

---

## Report pages

| Page | Question |
|------|----------|
| Overview & Trends | Spotify keeps growing, but is popularity growing with it? |
| Genres | Which genres are biggest, which are most popular, and is big the same as popular? |
| Audio Features | Do danceability, energy, valence, tempo or acousticness drive popularity? |
| Artists & Collabs | Who leads, do a few artists take most streams, and does a collab help? |
| Explicit & Top 100 | Do explicit songs do better, and what makes a top-100 song different? |

The full written report (question, data sources, cleaning steps, data model, DAX measures, findings) is in [`docs/Spotify_Project_Report.pdf`](docs/Spotify_Project_Report.pdf).

## Data model

Star schema with `Dim_Track` at the centre:

- **Dimensions:** `Dim_Track`, `Dim_Genre`, `Dim_Album`, `Dim_artist`, `Dim_Date`
- **Facts:** `Fact Table` (popularity and audio features), `App_Data` (streaming data)
- **Bridge:** `new_bridge` (many-to-many between tracks and artists)
- **Measures:** 40 DAX measures in the `Measures_` table

![Data model](docs/images/data_model.png)

## Repository structure

```
.
├── <ProjectName>.pbip                  # Entry point - open this file in Power BI Desktop
├── <ProjectName>.Report/               # Report definition (pages, visuals, layout)
│   ├── definition.pbir
│   └── ...
├── <ProjectName>.SemanticModel/        # Semantic model (tables, relationships, DAX, Power Query)
│   ├── definition.pbism
│   ├── definition/                     # TMDL files (or model.bim)
│   └── ...
├── data/                               # Source CSV files (see "Data" below)
├── docs/
│   ├── Spotify_Project_Report.pdf
│   └── images/
├── .gitignore
└── README.md
```

> Replace `<ProjectName>` with the actual name of your `.pbip` file.

## Requirements

- Power BI Desktop (recent version)
- Power BI Project (PBIP) save option enabled:
  **File > Options and settings > Options > Preview features > Power BI Project (.pbip) save option**
  (restart Power BI Desktop after enabling it)

## Getting started

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```
2. Get the data files (see [Data](#data)) and place them in the `data/` folder.
3. Double-click `<ProjectName>.pbip` to open it in Power BI Desktop.
4. If prompted, update the source path: **Home > Transform data > Data source settings** (or edit the file-path parameter in Power Query) so it points to your local `data/` folder.
5. Click **Refresh**.

## Data

The project uses two CSV datasets:

| Dataset | Used for |
|---------|----------|
| Spotify tracks dataset | Tracks, artists, albums, genres, popularity, explicit flag, duration, audio features |
| Most-streamed-songs dataset | Spotify streams, TikTok / YouTube / Shazam / playlist metrics, release date |

Add the download links and licences of your datasets here (for example, Kaggle pages). If the files are small enough you can commit them to `data/`; if they are large (over 50 MB, GitHub warns; 100 MB is the hard limit), either leave them out of the repository and document where to download them, or track them with [Git LFS](https://git-lfs.com).

## Publishing this project to GitHub

### 1. Save the project as PBIP

In Power BI Desktop: **File > Save as** and choose **Power BI Project (*.pbip)**. Pick an empty folder; Power BI creates the `.pbip` file and the `.Report` and `.SemanticModel` folders.

### 2. Add a `.gitignore`

Create a `.gitignore` in the project root so that local cache and user settings are not committed:

```gitignore
# Power BI local files
**/.pbi/localSettings.json
**/.pbi/cache.abf

# Optional: large raw data (document the download link in the README instead)
# data/*.csv

# OS / editor files
.DS_Store
Thumbs.db
.vscode/
```

> Power BI usually creates a `.gitignore` for the `.pbi` files automatically. Check that it exists and add the extra lines above.

### 3. Create the repository on GitHub

On github.com click **New repository**, enter a name, do **not** add a README or `.gitignore` (you already have them), and create it.

### 4. Initialise Git and push

Run these commands inside the project folder:

```bash
git init
git add .
git commit -m "Initial commit: Spotify Power BI project (PBIP)"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

### 5. Later changes

```bash
git add .
git commit -m "Describe what you changed"
git push
```

Tip: close Power BI Desktop (or save first) before committing, so the files on disk are the latest version.

## Notes for contributors

- Work on a branch and open a pull request; the TMDL/JSON files show measure, relationship and visual changes as readable diffs.
- Do not commit credentials, personal file paths, or `cache.abf`.
- Keep measure names stable; report visuals reference them by name.

## Key DAX measures

| Group | Examples |
|-------|----------|
| Basics | `Total Tracks`, `Total Artists`, `Avg Popularity` |
| Streams & matching | `Total Streams`, `Match Rate %`, `Cumulative Streams`, `Streams YoY %` |
| Genre | `Genre Rank by Popularity`, `Popularity vs Overall` |
| Audio features | `Avg Danceability`, `Avg Energy`, `Corr Danceability` |
| Artists | `Artist Rank by Streams`, `Artist Hit Tracks`, `Top 10 Artists Stream Share %` |
| Explicit / collabs / top 100 | `Explicit Gap`, `Featured Streams Gap %`, `Top100 Avg Popularity` |
| Dynamic titles | `Title Genre`, `Title Explicit`, `Title Featured`, `Title Top100`, `Title Match` |

The complete list is in the written report and in the `Measures_` table of the semantic model.

## Main findings

- Total streams keep accumulating, but the average popularity of newer songs is much lower than that of older ones.
- Genre size does not explain popularity; genre, not catalogue size, separates popular from unpopular.
- No single audio feature drives popularity; mid-range values do best.
- The top 10 artists hold about 19.7% of streams; collaborations do not increase streams per song.
- Explicit songs are about 4 points more popular on average; top-100 songs average 51.2 popularity vs 33.2 for the rest.

## Licence

Add a licence (for example MIT) and check the licences of the source datasets before publishing.

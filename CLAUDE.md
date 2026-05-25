# CLAUDE.md

## Project Overview

Open Hadith Library — a data-only repository containing full databases of 9 canonical Hadith collections in CSV format. No application code, no build system, no tests. The repo is a reference dataset for developers building Islamic apps and search tools.

**License:** Open Database License (ODbL 1.0)

## Repository Structure

```
├── Sahih_Al-Bukhari/       # 7,008 ahadith
├── Sahih_Muslim/           # 5,362 ahadith
├── Sunan_Abu-Dawud/        # 4,590 ahadith
├── Sunan_Al-Tirmidhi/      # 3,891 ahadith
├── Sunan_Al-Nasai/         # 5,662 ahadith
├── Sunan_Ibn-Maja/         # 4,332 ahadith
├── Maliks_Muwataa/         # 1,594 ahadith
├── Musnad_Ahmad_Ibn-Hanbal/ # 26,363 ahadith
├── Sunan_Al-Darimi/        # 3,367 ahadith
├── image/README/           # README images
├── Hadith_Books.jpg
├── README.md
└── LICENSE
```

## CSV File Conventions

Each collection directory contains exactly **2 CSV files**:

### 1. Plain text (without diacritics)
- Filename pattern: `<collection>_ahadith.utf8.csv`
- Columns: `hadith_number`, `hadith_text` (2 columns)
- Clean text with no RTL markers or double-spacing
- Intended for **search indexing only** — never display this version to users

### 2. With diacritics (mushakkala) and elaboration (mufassala)
- Filename pattern: `<collection>_ahadith_mushakkala_mufassala.utf8.csv`
- Columns: `hadith_number`, `hadith_text`, `elaboration` (3 columns)
- Contains Arabic diacritics (tashkeel) for proper reading
- Contains RTL characters surrounding important words and narrator names for highlighting
- This is the **display version** — always show ahadith with diacritics

### Exceptions
- **Musnad Ahmad ibn Hanbal**: File is named `*_mushakkala.utf8.csv` (no `mufassala` suffix) — has only 2 columns (no elaboration)
- **Sunan Al-Darimi**: File is named `*_mushakkala_mufassala.utf8.csv` but has only 2 columns (no elaboration despite the filename)

## Data Format Details

- **Encoding:** UTF-8 throughout
- **CSV quoting:** All fields are double-quoted
- **No header row** — data starts on line 1
- **RTL markers:** The mushakkala versions use special RTL characters around important words (narrator names, key terms). These can be used for highlighting; see the [StackOverflow explanation](https://stackoverflow.com/a/45018642/3578585)
- **Double-space convention:** Important words in the mushakkala version are also surrounded by 2 spaces on each side (alternative to RTL character for highlighting)
- **Search strategy:** Search against the plain (no-diacritics) version, return results from the mushakkala version. This avoids Arabic diacritics interfering with search matching.

## Working with This Repo

### What to do
- Add new collections following the existing naming conventions
- Maintain the two-file-per-collection pattern (plain + mushakkala)
- Keep UTF-8 encoding for all CSV files
- Use the diacritics-removal code at https://gist.github.com/mhashim6/7d96f7ea274c9eb7e509798a332d78ac when generating plain versions

### What NOT to do
- Do not add application code — this repo is data only
- Do not modify CSV files without preserving UTF-8 encoding
- Do not remove RTL characters from mushakkala files (they serve a purpose)
- Do not use the plain version as a display database
- Do not add a header row to CSV files (existing consumers expect data on line 1)

## Upstream Source

The original CSV files come from the [hadith-islamware repository](https://github.com/ceefour/hadith-islamware).

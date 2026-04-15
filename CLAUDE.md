# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

**Setup:**
```bash
poetry install
```

**Testing:**
```bash
pytest                  # run all tests
pytest --cov            # run with coverage
pytest tests/test_pdf_reader.py::TestClassName::test_method  # run a single test
```

**Linting:**
```bash
pylint src/             # pylint
flake8 .                # flake8 (max-line-length=127, max-complexity=10; errors E9,F63,F7,F82 are blocking)
```

**Build:**
```bash
poetry build
```

## Architecture

`scientific-pdf-loader` extracts text and images from scientific PDFs using region-of-interest (ROI) bounding boxes. It is designed as a preprocessing step for LLM/RAG pipelines, where filtering out headers, footers, and page numbers is critical.

**Package source:** `src/scientific_pdf_loader/`

**Single module:** All logic lives in `src/scientific_pdf_loader/pdf_reader.py`. There are no submodules.

### Key abstractions

- **`TobisPDF`** — main class. Constructed with a PDF path, document metadata, and two ROI rectangles:
  - `roi_text`: the bounding box (x, y, width, height in PDF points) for body text
  - `roi_pg_number`: the bounding box for the page number region
  - `page_offset`: optional `(start, stop)` tuple to restrict extraction to a page range

  Core methods: `extract_text(page)` → `TobiasPage | None`, `extract_image(page)` → list of images.

- **`TobiasPage`** — Pydantic v2 model representing one extracted page. Fields: `title`, `release_date`, `author`, `publisher`, `page_content`, `page_number`.

- **Utility functions:** `points_from_coordinates` converts (x, y, w, h) to (x1, y1, x2, y2); `get_text_from_page` and `get_page_number_from_page` do the actual PyMuPDF calls against a clipped rect.

### Data flow

```
TobisPDF(path, roi_text, roi_pg_number) 
  → PyMuPDF document loaded
  → for each page: extract_text(page)
      → check page_offset bounds
      → get_text_from_page(page, roi_text)       # body text
      → get_page_number_from_page(page, roi_pg_number)  # logical page number (falls back to physical index)
      → return TobiasPage(metadata + content)
  → for each page: extract_image(page)
      → return list of embedded images
```

**Coordinates** are in PDF points (1/72 inch). The ROI approach is the central design decision — it avoids noise from running headers/footers that would degrade downstream LLM/RAG quality.

### CI

GitHub Actions (`.github/workflows/python-package.yml`) runs flake8 and pytest against Python 3.11, 3.12, and 3.13 on Ubuntu 22.04. flake8 failures on E9/F63/F7/F82 errors block the build.

Test data (a sample PDF) lives in `data/` (gitignored for actual data files, but the sample is committed).

# indonesia-election-pdf-lattice-extractor
This repository contains a Google Colab–based workflow for converting scanned Indonesian election result forms (PDFs) into clean CSV tables using Camelot’s **lattice** mode. The goal is to support scalable, transparent digitization of historical election archives, without manual retyping.
## 1. Problem Statement
Historical election records in Indonesia are often stored as scanned PDFs of paper forms.  
These scans usually contain well-structured tables with vote counts by municipality or polling station, but:
- OCR engines (including Adobe’s) read text line-by-line and lose the table structure.
- Popular PDF text scrapers like `pdfplumber` operate on the OCR text layer, not the visual grid.
- As a result, extracted output is a jumble of numbers and labels instead of a usable table.
This project addresses that gap by using a table-extraction approach that relies on the **visual layout** (lines and borders) rather than the OCR text stream.
## 2. Methodology
### 2.1 Overall Approach
We use the Python library **Camelot** in `lattice` mode to detect tables from scanned PDFs based on their grid lines and geometry.
Key design choices:
- Treat PDFs as images and detect **table borders** instead of reading OCR text.
- Apply a **two-pass lattice strategy**:
  - Pass 1: Unconstrained lattice scan over the whole page.
  - Pass 2: If needed, constrained scan using manually tuned coordinates.
- Standardize input by:
  - Dropping non-tabular “admin” pages (pages 1–2) that contain logistics, turnout, and printing data.
  - Focusing on pages with consistent tabular layouts (vote counts by region).
  ### 2.2 Colab Workflow
  1. **Environment setup**
   - Install core dependencies:
     - `camelot-py` for table extraction.
     - `tabulate` for pretty-printing tables in the notebook.
   - Configure Python imports and paths so Colab uses the correct Camelot version.
2. **Directory setup**
   - Remove the default Colab `/content/sample_data` directory if it exists.
   - Create:
     - `/content/sample_pdfs` for input PDFs.
     - `/content/output` for exported CSVs.
   - Make the directory creation idempotent so cells can be rerun safely.
 3. **PDF upload and housekeeping**
   - Use Colab’s `files.upload()` widget to upload one or more multi-page PDFs.
   - Move all uploaded PDFs into `/content/sample_pdfs`.
   - Clean any stray PDFs from the root `/content` directory.
   - List the PDFs found in `/content/sample_pdfs` for verification.
 4. **Table extraction (two-pass lattice)**
   For each PDF in `/content/sample_pdfs`:
   - **Pass 1: Unconstrained lattice**
     ```python
     tables = camelot.read_pdf(pdf_path, flavor="lattice")
     ```
     Camelot scans the page(s) for visible grid lines and infers table cells from their intersections.
   - **Pass 2: Constrained lattice (fallback)**
     If no tables are found, run:
     ```python
     tables = camelot.read_pdf(
         pdf_path,
         flavor="lattice",
         table_areas=["50,750,500,50"]  # example coordinates: left, top, right, bottom
     )
     ```
     This focuses Camelot on a specific region where the table is expected.
   - **Selection logic**
     - If Pass 1 finds tables, use those.
     - Else, if Pass 2 finds tables, use those.
     - Else, log that no tables were detected for that PDF and continue.
5. **Export and data cleaning**
   For PDFs where at least one table is detected:
   - **Exports**
     - `filename.csv.zip`: all detected tables from the PDF as CSVs.
     - `filename_first_table.csv`: the first (main) table.
   - **Cleaning steps**
     - Strip leading/trailing whitespace from all cells.
     - Normalize “empty” or invalid values (e.g., `""`, `"nan"`, `"NULL"`) to proper missing values.
     - Optionally fill missing values for display.
     - Reset the index so row numbering is clean and sequential.
   - **Console preview**
     - Show the cleaned first table with `tabulate` for visual inspection.
     - Print basic stats:
       - Shape (rows × columns).
       - Camelot parsing report (accuracy, whitespace, etc.).
## 3. Data Sources and Project Context
This repository grew out of a group independent study at Brown University (Fall 2025) focused on extracting **district and subdistrict–level results from the 2024 Indonesian elections**. We were given scanned result forms and tasked with building code to read non-OCR tabular data, reconstruct the tables, and export them to analysis-ready CSVs.
### 3.1 Indonesian Election Archive (IEA)
The work was conducted in collaboration with the **Indonesia Election Archive (IEA)**, a longitudinal database of Indonesian election institutions, candidates, and results.[web:35][web:47] We accessed sample 2024 result forms through **Professor Jóhanna K. Birnir** (Lionel Bauman Professor of Politics, Department of Government and Politics, University of Maryland), who leads the IEA project.
Relevant links:
- IEA description: https://rdcu.be/ez4sj   
- IEA site (future releases may incorporate this code): https://jkbirnir.github.io/IEA/
### 3.2 Source documents
Input data consists of **scanned PDFs of official Indonesian election result forms** at district and subdistrict levels. These are high-resolution scans of paper tables with clear grid lines but an OCR text layer that does **not** preserve table structure. Our pipeline therefore treats the PDFs as images and uses Camelot’s lattice method to recover the table geometry rather than scraping raw OCR text.
### 3.3 Why this matters
Indonesia’s decentralized elections generate rich but fragmented data, often locked in PDFs and heterogeneous formats. Creating reliable, machine-readable tabulations at subnational levels enables research on representation and party competition, improves transparency and public oversight, and supports long-run maintenance of a **public election archive**.
### 3.4 Role of this project
This repository contributes:
- A **Colab-based extraction workflow** tuned to Indonesian election forms (page filtering, two-pass lattice detection, cleaning, and CSV export).
- Outputs designed to align with the IEA data model for future integration.
- A teaching-oriented codebase used to train student researchers in reproducible election data workflows. We presented the methods and results to Professor Birnir and collaborators as part of the IEA’s ongoing development.[web:35][web:39][web:42]
### 3.5 Support at Brown
This project was supervised as a group independent study by **Professor Dawn Brancati** (Brown University), who helped shape the core research question, its relevance for democratic accountability and election integrity, and facilitated our connection to the **Indonesia Election Archive (IEA)** team.
We also received guidance from **Brown University’s social science data librarians** in the Brown University Library, who advised on data organization, documentation, and reuse for social science research projects.
## 4. Results and Findings
### 4.1 Extraction quality
In our tests on a sample of Indonesian election forms, the lattice-based approach:
- Recovered table structure reliably when grid lines were clear and undamaged.
- Produced CSVs that could be ingested directly into analysis tools (pandas, R, Excel).
- Dramatically reduced manual data entry time compared to hand transcription.
Camelot’s parsing report for each table includes:
- `accuracy`: proportion of correctly identified table cells (we typically look for > 0.90).
- `whitespace`: proportion of empty/whitespace cells (< 0.20 is usually acceptable).
- `bordered`: whether a table is fully surrounded by borders (1.0 indicates a complete border).
We use these metrics to triage outputs:
- Tables with strong metrics move directly into the analysis pipeline.
- Tables with low accuracy / high whitespace are flagged for manual review.
### 4.2 Limitations and known issues
This workflow has some important limitations:
- **Handwritten entries**  
  Handwritten numbers and notes in margins are often missed or misread by OCR and aren’t captured in the tabular output.
- **Merged or irregular cells**  
  Complex headers with merged rows/columns may be misaligned or split incorrectly in the CSV.
- **Poor scan quality**  
  Faint, skewed, or heavily damaged scans can break lattice detection, leading to missing or partial tables.
- **No automated value validation**  
  The pipeline checks whether extraction succeeded and provides structural metrics, but it does not verify that individual numbers are correct. Spot-checking is still required for critical values.
## 5. How to Use This Repository
### 5.1 Requirements
- A Google account (for Google Colab).
- A modern browser.
- PDFs of scanned election forms (or similar tabular PDFs).
Python dependencies (installed automatically in Colab):
- `camelot-py`
- `pandas`
- `numpy`
- `tabulate`
### 5.2 Run the notebook
1. Open the main notebook in Colab (link here once you push it):  
   `notebooks/camelot_lattice_extractor.ipynb`
2. Run the setup cells to install dependencies and create directories.
3. Upload your PDFs when prompted.
4. Run the extraction cells.
5. Download the generated CSVs from `/content/output` or mount Google Drive to save them.

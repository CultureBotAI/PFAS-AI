# AGENTS.md

Guidance for coding agents working in this repository. `CLAUDE.md`, `.goosehints` and `.github/copilot-instructions.md` are symlinks to this file: edit `AGENTS.md` and keep the links.

Read [docs/agents/pipeline-reference.md](docs/agents/pipeline-reference.md) before adding or changing a search module, an extension script, the extend2 PDF download and extraction steps, a parser, the Excel-merge, publication cross-reference or consistency-validation scripts, the PFAS search terms, reaction categories, or the LinkML schema and its generated models, and before running the LinkML tools by hand. It also holds the full directory tree.

## Repository Overview

PFAS-AI - ML-enabled automated data pipeline for PFAS biodegradation research. Extends small seed datasets (originally 6 organisms and 23 publications; the base TSVs held 116 genome and 38 publication records on 2026-12-04) into comprehensive research databases by integrating NCBI, KEGG, UniProt, PDB, and other biological databases.

**Scientific Focus**: Per- and polyfluoroalkyl substances (PFAS) biodegradation using machine learning-guided microbial consortia design. Key targets: C-F bond cleavage enzymes (dehalogenases, defluorinases), fluoride resistance (CrcB, FEX transporters), hydrocarbon degraders for PFAS backbone metabolism, and dechlorinating microbes with potential C-F bond cleavage activity.

## Commands

### Dependency Management
**Always use `uv`** for managing dependencies. Never use `pip`.
- `uv sync` or `make install` - Install dependencies
- `uv run <command>` - Run commands in project environment
- Favor Makefile targets; run the underlying commands with `uv run` otherwise

### Pipeline Commands (via Makefile)

**Complete Extension Pipeline**:
```bash
make convert-excel        # 1. Excel → TSV (prerequisite)
make update-all           # 2. Extend all tables (extend1)
make extend2              # 3. PDF download → extraction (extend2)
make extendbypub          # 4. Cross-reference publications
make validate-consistency # 5. Validate data
make validate-schema      # 6. Validate against LinkML
make status               # 7. Check results
```

**Individual Table Extensions** (extend1; `make update-all` runs all of these):
- `make update-genomes` - NCBI Assembly/BioSample for PFAS microbes
- `make update-biosamples` - NCBI BioSample search for PFAS-relevant samples
- `make update-pathways` - KEGG/MetaCyc dehalogenation pathways
- `make update-genes` - UniProt/KEGG dehalogenases and fluoride exporters
- `make update-structures` - PDB structures for dehalogenases
- `make update-publications` - PubMed/arXiv PFAS literature
- `make update-datasets` - Multi-repository dataset search
- `make update-chemicals` - PubChem/CHEBI PFAS compounds
- `make update-assays` - Fluoride/PFAS detection protocols
- `make update-reactions` - RHEA/KEGG biochemical reactions
- `make update-transcriptomics` - SRA/GEO RNA-seq datasets
- `make update-strains` - Culture collection IDs and procurement
- `make update-media` - Growth media formulations
- `make update-bioprocesses`, `make update-screening`, `make update-protocols` - manual-entry placeholders that only print the template path

**Update Specific Tables**:
```bash
# With custom source labels:
uv run python src/chemical_search.py --source-label extend2
uv run python src/assay_search.py --source-label extend2

# Extract from specific PDF directory:
uv run python src/extract_from_documents.py --pdf-dir data/publications --output-dir data/txt/sheet
```

**Reaction Data Management**:
- `make merge-reactions` - Merge PFAS_Reactions category files (static reference data: 113 reactions in the five category files, 107 after the merge drops duplicate reaction identifiers)
- PFAS_Reactions_* files in `data/txt/sheet/PFAS_Reactions/` are static reference data (not extended)
- New reactions extend main `PFAS_Data_for_AI_reactions_extended.tsv` only (no category-specific extensions)
- The reactions table includes a `reaction_category` column from that reference data; categories and per-file counts are in `data/txt/sheet/PFAS_Reactions/README.md`

**KG-Microbe Integration**:
- `make create-kg-db` - Create DuckDB knowledge graph `data/kgm/kg-microbe.duckdb` (generated) from the TSV files in `data/kgm/`
- `make query-kg-db` - Query knowledge graph (see `data/kgm/README.md` for the Python API, class `KnowledgeGraphDB` in `src/kg_analysis/kg_database.py`)

**Merge Excel Updates**:
```bash
make merge-excel-dry-run  # Preview merge without applying
make merge-excel          # Merge Excel updates while preserving generated data (creates backups)
make validate-consistency # Validate after merge
```

### Testing and Validation
```bash
make test                   # Run doctests and validation
make validate-schema        # TSV → YAML → LinkML schema validation (types, patterns, ontology terms)
make validate-consistency   # Cross-sheet referential integrity, fuzzy genus-level organism matching
make gen-linkml-models      # Generate src/linkml_models.py from schema
uv run ruff check src/      # Linting
uv run ruff format src/     # Code formatting
```

### Makefile targets that point at missing files (checked 2026-12-04)
- `make test` runs `test_annotation_urls.py` from the repo root; the file is `src/test_annotation_urls.py`, which also calls `get_annotation_download_url` without importing it (needs `from ncbi_search import get_annotation_download_url`). Its doctest steps are `uv run python -m doctest src/parsers.py -v` and the same for `src/ncbi_search.py`.
- `make add-annotations` runs `add_annotation_urls.py` from the repo root; the file is `src/add_annotation_urls.py`.
- `make extend-api` runs `src/extend_api.py` and `make extend-from-pfas-degraders` runs `src/extend_from_pfas_degraders.py`; neither file is in the repository.
- `make create-kg-db` runs `src/kg_database.py`; the module is `src/kg_analysis/kg_database.py` (`uv run python src/kg_analysis/kg_database.py --create --stats`).
- `make query-kg-db` runs `examples/query_knowledge_graph.py`, which is not in the repository.

## Data Pipeline

**Two-Phase Extension Model**:
1. **extend1 (Database Enrichment)**: seed TSVs → NCBI, KEGG, UniProt, PDB searches with PFAS-specific terms → extended TSV files with `source=extend1` and download URLs (BioSample: landing page)
2. **extend2 (Document Extraction)**: publication URLs → download PDFs → markdown → extracted rows in chemicals, assays, bioprocesses with `source=extend2` or DOI; `extendbypub` appends publication IDs to the source column with `|` delimiter

**Source Provenance System**:
All extended rows include a `source` column:
- `extend1` - Initial database search extension
- `extend2` - Second round PDF extraction
- DOI (e.g., `10.1016/j.jhazmat.2021.126361`) - Extracted from specific papers
- Combined (e.g., `extend2|10.1016/j.jhazmat.2021.126361`) - After cross-referencing

## Development Principles

### Testing
- Use doctests liberally - these serve as both explanatory examples for humans and as unit tests (see `parsers.py`, `ncbi_search.py` for examples)
- For longer examples, write pytest tests
- pytest functional style (NOT unittest OO); use modern pytest idioms, including `@pytest.mark.parametrize` to test for combinations of inputs
- Mark external API tests with `@pytest.mark.integration` (also usable for any test with external dependencies)
- **Never write mock tests** unless explicitly requested. I need to rely on tests to know if something breaks
- Do not "fix" issues by changing or weakening test conditions - fix the underlying issue. Try harder, or ask questions if a test fails.

### Code Style
- Always use type hints; always document methods and classes (docstrings, Google style)
- Pydantic/LinkML for data objects, dataclasses for state in engine-style OO classes
- Declarative principles are favored
- **Fail fast** - avoid try/except blocks, these can mask bugs
- DRY principle: avoid repeating chunks of code, but also avoid premature over-abstraction

### API Integration
- Respect rate limits (0.5-1.0 sec delays via `time.sleep()`) between API calls
- Handle missing/malformed data gracefully
- Generate **valid download URLs**, not just landing pages (e.g. NCBI annotation FTP URLs via `get_annotation_download_url()`)
- Current gap: `get_biosample_download_url()` returns the BioSample page (which links to SRA data), not a direct download URL
- Each search module removes duplicates based on unique IDs
- Use `Bio.Entrez` for NCBI (requires `Entrez.email` configuration)

### File Handling
- Sanitize all output filenames via `sanitize_filename()` (spaces → underscores)
- Use pandas for TSV: `pd.read_csv(sep='\t')`, `df.to_csv(sep='\t')`
- Output files: `data/txt/sheet/PFAS_Data_for_AI_*_extended.tsv`
- Input Excel: `data/sheet/PFAS Data for AI.xlsx`

## Important Notes

- **Repo uses Makefile**, not justfile
- **No tests/ directory** - tests are embedded as doctests or in src/
- **No mkdocs site** - documentation is README.md, this file, `docs/agents/`, `data/kgm/README.md` and `data/txt/sheet/PFAS_Reactions/README.md`
- **Flat src/ structure** - Python files in src/ directly, NOT src/pfas_ai/
- **NCBI Entrez.email** should be configured (currently `your.email@example.com`)
- **Source Provenance**: All extended data tracked via source column (extend1, extend2, DOI)
- **Publication Tracking**: Source columns support `|` delimiter for multiple references
- **Merge Strategy**: `merge-excel` backs up TSV files before intelligent merge
- **Data is extensible**: Started with 6 organisms, designed to grow to 100+

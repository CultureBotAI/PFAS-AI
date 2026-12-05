# Pipeline reference for agents

Detail moved from `AGENTS.md` on 2026-12-04. Read it before adding or changing a search module, an extension script, the extend2 PDF download and extraction steps, a parser, the Excel-merge, publication cross-reference or consistency-validation scripts, the PFAS search terms, reaction categories, or the LinkML schema and its generated models, and before running the LinkML tools by hand. The rules in `AGENTS.md` apply to all of this work.

## Directory Structure
```
src/                      # Flat Python module structure (NO src/pfas_ai/ subdirectory)
  parsers.py             # Excel/Word/PDF converters with filename sanitization
  ncbi_search.py         # NCBI Assembly/BioSample search + annotation URL generation
  *_search.py            # Database-specific search modules (pathway, gene, structure, etc.)
  extend_*.py            # Pipeline automation scripts
  validate_consistency.py # Cross-sheet validation with fuzzy organism matching
  tsv_to_linkml.py       # TSV → LinkML YAML converter
  merge_excel_updates.py # Intelligent Excel merge preserving generated data
  extend_by_publication.py # Publication cross-reference with keyword matching
  kg_analysis/           # KG-Microbe DuckDB integration
    kg_database.py       # Knowledge graph database operations
schema/
  pfas_biodegradation.yaml # LinkML schema (17 record classes: genomes, genes, reactions, etc.)
data/
  sheet/                 # Original Excel: "PFAS Data for AI.xlsx"
  txt/sheet/             # Converted TSV + *_extended.tsv files
    PFAS_Reactions/      # Static reference: category-specific reaction files (not extended)
  publications/          # Downloaded PDFs
  kgm/                   # KG-Microbe TSV files and kg-microbe.duckdb
Makefile                 # Pipeline automation (NO justfile)
```

## Data Pipeline Architecture

**Two-Phase Extension Model**:

1. **extend1 (Database Enrichment)**: Query external APIs to find related data
   - Input: base TSV files (original seed: 6 organisms, 23 publications; 116 genome and 38 publication records on 2026-12-04)
   - Process: Search NCBI, KEGG, UniProt, PDB with PFAS-specific terms
   - Output: Extended TSV files with `source=extend1`
   - URL Generation: download links; NCBI annotation: an FTP path pattern with wildcards, so the user finds the file; BioSample: landing page

2. **extend2 (Document Extraction)**: Extract experimental data from publications
   - Input: Publication URLs from publications table
   - Process: Download PDFs → convert to markdown → extract data
   - Output: Additional rows in chemicals, assays, bioprocesses with `source=extend2` or DOI
   - Cross-Reference: `extendbypub` appends publication IDs to source column with `|` delimiter

**Reaction Categories**: Reactions table includes `reaction_category` column (from PFAS_Reactions reference data). The counts below are rows in the category files (113 reactions); `make merge-reactions` drops duplicate reaction identifiers, so `PFAS_Data_for_AI_reactions_extended.tsv` holds 107 (15/38/17/10/27 in the order below) and no `important_genes` rows (counted 2026-12-04):
- `dehalogenase` - C-F bond cleavage (16 reactions)
- `fluoride_resistance` - Fluoride transport (38 reactions)
- `hydrocarbon_degradation` - Alkane metabolism (19 reactions)
- `known_pfas_degraders` - Validated PFAS degraders (11 reactions)
- `oxygenase_cometabolism` - Oxygenase pathways (29 reactions)
- `important_genes` - Non-enzymatic genes (3 entries)
- Category files are in `data/txt/sheet/PFAS_Reactions/` as static reference (not extended)

**Data Validation** (two independent levels):
1. **Schema Validation**: TSV → YAML → LinkML schema validation (types, patterns, ontology terms)
2. **Cross-Sheet Consistency**: Referential integrity with fuzzy genus-level matching for organism names

## Module Organization

**Core Utilities** (`parsers.py`):
- `xlsx_to_tsv()`, `docx_to_text()`, `pdf_to_text()`
- All functions sanitize filenames and use pandas for TSV I/O

**Search Modules** (`*_search.py`):
Each database integration follows the same pattern:
- Query API with PFAS-specific search terms
- Extract structured data
- Generate download URLs
- Return pandas DataFrame

**Extension Scripts** (`extend_*.py`):
Pipeline automation that:
1. Reads seed TSV file
2. Calls appropriate search module
3. Deduplicates and merges results
4. Writes `*_extended.tsv` with source column

**Advanced Workflows**:
- `merge_excel_updates.py`: 3-way merge (Excel + base TSV + extended TSV) with backup
- `extend_by_publication.py`: Keyword-based publication matching across sheets
- `validate_consistency.py`: Cross-table validation with warnings (⚠️) and errors (❌)

## PFAS-Specific Search Terms

**Chemical Terms**: PFAS, perfluorinated, polyfluorinated, PFOA, PFOS, AFFF, C-F bond, defluorination, fluoride

**Functional Terms**: Dehalogenase, defluorinase, fluoroacetate dehalogenase, reductive dehalogenase (RdhA), haloalkane dehalogenase, fluoride exporter (CrcB, FEX)

**Organisms**: Pseudomonas, Hyphomicrobium, Acidimicrobium, Dehalococcoides, Desulfitobacterium, Rhodococcus, Mycobacterium

**Environments**: PFAS-contaminated sites, AFFF-impacted groundwater, wastewater treatment

## LinkML Schema

**Schema Location**: `schema/pfas_biodegradation.yaml`

**17 Record Classes** (plus the `Database` container class):
- **Core (7)**: GenomeRecord, BiosampleRecord, PathwayRecord, GeneProteinRecord, MacromolecularStructureRecord, PublicationRecord, DatasetRecord
- **Experimental (6)**: ReactionRecord, ChemicalCompoundRecord, AssayMeasurementRecord, BioprocessConditionsRecord, ScreeningResultRecord, ProtocolRecord
- **New (4)**: TranscriptomicsRecord, StrainRecord, GrowthMediaRecord, MediaIngredientRecord

**Ontology Mappings** (the schema's declared prefixes): NCBI (Gene), NCBITaxon, SRA, CHEBI, ENVO, UniProtKB, GO, EC, RHEA, KEGG, PDB, DOI, PMID, OBI, BAO, PubChem, ChEMBL

**Using LinkML Tools**:
```bash
make validate-schema     # Complete workflow: TSV→YAML→validate
make gen-linkml-models   # Generate src/linkml_models.py from schema

# Manual commands:
uv run gen-python schema/pfas_biodegradation.yaml > src/linkml_models.py
uv run gen-json-schema schema/pfas_biodegradation.yaml > schema/schema.json
uv run python src/tsv_to_linkml.py --data-dir data/txt/sheet --output data/linkml_database.yaml
uv run linkml-validate -s schema/pfas_biodegradation.yaml data/linkml_database.yaml
```

## KG-Microbe

**Database Location**: `data/kgm/kg-microbe.duckdb` (created from TSV files)

The Python API is the `KnowledgeGraphDB` class in `src/kg_analysis/kg_database.py`; see `data/kgm/README.md` for usage examples. Training categories and feature extraction are described in `README.md` (Machine Learning Integration).

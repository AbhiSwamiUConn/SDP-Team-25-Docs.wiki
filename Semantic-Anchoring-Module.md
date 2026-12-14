**Semantic Anchor Module (What We Took From the POC)**

The semantic anchor module, packaged as `semantic_anchor`, works out what each column of a BOM table means. TE documents do not name columns the same way: one drawing says "QTY REQD" and another says "Quantity," and one says "P/N" where another says "Part Number." The module maps these titles to one fixed set of eight roles: `ITEM_NO`, `PART_NO`, `DESCRIPTION`, `QTY`, `MATERIAL`, `DWG_SIZE`, `REMARKS` and `REV`. Later steps can then read any supported BOM the same way.

As with the OCR module, we ported the POC's logic instead of starting over. In the POC, this code was split between the schema inference file, the LLM file and the main extraction script. We pulled it into one package that imports nothing from the POC and whose core library has no third-party dependencies.

### The pipeline we kept

For each table, the module tries up to three methods in the same order as the POC and stops at the first that works:

1. **Vocabulary.** Every row is compared with a list of 44 known column titles. A row scores one point per role found, plus 1.5 for each of part number, description and quantity. The best row is accepted as the header if it scores at least 2.0 and has at least two of the three identifier roles: part number, item number and description.
2. **Transposed table.** Some tables are turned on their side, with titles running down the first column. If no header row is found, the module checks for this layout and converts the table into normal records.
3. **LLM fallback.** If both methods fail, a local Ollama model can be asked to find and map the header. This is optional and off by default.

A title matches when it equals a known title, contains one ("QTY REQD PER ASSY" contains "QTY"), or is a part of one at least four characters long. The longest match wins. The length rule stops a short title like "NO" from being read as "PART NO."

We also kept two special cases from the POC. When a short "P/N" column appears beside a "STANDARD PART NO" column, the short one is treated as the item number and the standard one as the part number. Some BOMs also cover several products and title each quantity column with a product number, such as 1955439. The module marks these columns as quantities and records which product each belongs to.

### What we changed

| POC | Semantic anchor module |
|---|---|
| Column titles and thresholds hard-coded in the source | All in a typed `AnchorConfig`, with the POC's values as defaults |
| Calls the LLM whenever the rules are inconclusive | LLM is off unless turned on |
| Accepts column titles from the LLM without checking them against the table | Keeps a title only if it appears in the chosen row |
| Unrecognized columns are dropped | Unrecognized titles are returned in `unmapped_titles` |
| Saves each header to a file and reuses it on later runs | No cache, so results do not depend on earlier runs |
| Mixed into the extraction script | Separate package that reads and writes JSON |

Two of these are worth explaining. First, the vocabulary is now data rather than code. Supporting a new document style means adding its titles to the configuration, for example adding "MENGE" as a title for quantity, without touching the matching logic. Second, checking the LLM's answers matters because a language model can invent a title that is not on the drawing. Any title that does not match a real cell in the chosen row is thrown out.

### Choosing the right layout

The OCR module returns several possible layouts for each page and leaves the final choice to this module. The semantic anchor module runs on every layout and ranks the results: first by whether a header was found, then by the number of identifier roles, how well the rows fit the header, how few titles were left unmapped, and whether there is a quantity column. The OCR layout score is only used to break ties. A clean-looking grid of drawing notes therefore loses to a rougher grid that reads as a real BOM.

### What we deliberately left behind

We did not copy the POC's code for reading the product number from the title block, its confidence formula, or its row validation and filtering, because none of these are about what a column title means. The POC also has a second, separate title list for spreadsheet imports. We left it alone for now, but it should eventually use this module so there is only one vocabulary.

### Current status

The library, command-line interface, HTTP API and Docker image are written, and the module is deployed on Amazon EC2.

**Testing.** The repository contains one automated smoke test. It starts the Docker container without network access, sends it a sample BOM as plain rows and again in the OCR module's format, and checks that every column gets the right role. It also checks that the module picks the real BOM over a higher-scoring layout that contains only a title. A set of 39 unit tests passes on synthetic tables but has not been committed yet.

The module has not been tested on real TE BOMs, which is the most important next step. It also has known limits: a title that resembles nothing in the vocabulary stays unmapped, and header titles split across two rows are not combined. We plan to collect more column titles from the sponsor and to look into fuzzy matching for OCR misreads.
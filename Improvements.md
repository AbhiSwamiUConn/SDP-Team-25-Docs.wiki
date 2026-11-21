# Improvements to the Existing POC

## Overview

During our work on the Smart Tooling Changeover Assistant (STCA), we identified several problems in the original proof-of-concept application.

The application was designed to extract bill of materials (BOM) information from PDF drawings. However, different drawings often use different table layouts, part number formats, and annotations.

The original code contained assumptions that worked for some documents but caused errors with others.

We improved the existing extraction and comparison logic to make the application more flexible, preserve important information, and reduce incorrect results.

The changes described below were made in the `psai_app_TEST` version of the original application. They should not be confused with the separate standalone OCR module developed by our team.

## 1. Improving Part Number Recognition

### Problem with the original code

The original code used strict patterns to identify production and component part numbers.

These patterns did not always recognize valid identifiers containing prefixes, letters, or additional annotations.

For example, a part number might appear with a revision letter beside it. If the application treated the revision as part of the identifier, it could store an incorrect value.

The application could also reject valid numbers that did not follow its expected format.

### Changes made

We expanded the recognition rules to support additional part number formats, including identifiers such as `1-480306-1`, `A123456-1`, and `PN12345`.

We also improved how the code separates revision markers from actual part numbers.

Additional checks help recover production numbers from drawing titles and partially recognized headers.

At the same time, we added safeguards to reduce the chance of confusing repeated drawing callouts with production part numbers.

### Why this helps

The application no longer depends on one narrow numbering format. It can recognize more valid identifiers while preserving the complete part number needed for later comparison.

## 2. Improving Quantity Column Mapping

### Problem with the original code

The original code relied partly on recognized production headers to identify quantity columns.

If a header was missing or unreadable, the application could lose track of a column or incorrectly associate its quantities with another production configuration.

This was especially problematic in drawings containing several production configurations.

### Changes made

We improved the position-based mapping logic so the application can detect physical quantity columns independently of their recognized names.

The code uses the locations of column headers and quantity values to determine which information belongs together.

We also preserved unnamed columns instead of automatically removing them.

Additional changes improved the handling of rotated layouts and quantity columns that do not appear in the expected position.

### Why this helps

Even when the application cannot recognize a production header, it can preserve the corresponding quantity column for review.

This reduces the risk of silently assigning quantities to the wrong production configuration.

## 3. Improving Obsolete Product Detection

### Problem with the original code

Some drawings mark production configurations as obsolete.

However, the word "OBSOLETE" may appear directly beside a product number or somewhere else on the page with a connecting line.

The original code did not always connect these annotations to the correct production configurations.

### Changes made

We added separate tracking for production status and improved the detection of obsolete annotations.

The updated logic checks for inline labels and connecting lines that point toward product identifiers.

We also updated the backend so confirmed obsolete configurations are excluded from active changeover data.

When an annotation is unclear, the application keeps the status unresolved for manual review.

### Why this helps

The application can distinguish active and obsolete configurations more reliably without automatically making decisions when the drawing is ambiguous.

## 4. Improving Component Table Extraction

### Problem with the original code

The original application relied heavily on detecting table borders using image-processing techniques.

This worked for some drawings, but thin or incomplete borders could cause rows to be split incorrectly.

As a result, the application sometimes extracted quantities without their corresponding component numbers.

### Changes made

We added an alternative extraction method using text positions from the PDF.

Instead of relying only on table borders, the application can group nearby text into rows and columns based on its location.

We also improved row grouping and validation to avoid accepting incomplete rows containing only quantities.

The updated logic supports tables with optional item numbers or descriptions.

### Why this helps

The application has another way to recover component information when table-border detection is unreliable.

This is particularly useful for PDFs containing selectable text but poorly defined table lines.

## 5. Handling Missing Descriptions Correctly

### Problem with the original code

Some BOM drawings contain component part numbers and quantities but no descriptions.

The original application could generate placeholder descriptions even though they were not present in the PDF.

This created a problem because users might assume those descriptions came from the original document.

### Changes made

We removed generated placeholder descriptions and updated the validation rules to accept valid component rows without a description.

When the original PDF does not provide a description, the field remains blank.

We also updated the review and import logic so missing descriptions do not automatically invalidate otherwise complete component records.

### Why this helps

The application preserves the original document's information without inventing missing values.

## 6. Improving Quantity Validation

### Problem with the original code

Some quantity values could be converted into integers without checking whether their original values were valid.

For example, a fractional quantity could be silently changed into a whole number.

The application also needed consistent validation across different import methods.

### Changes made

We updated quantity validation in the extraction, CSV import, Excel import, backend, and review interface.

The updated rules accept valid whole-number quantities, including values such as `2.0` and expressions such as `24+6`.

Nonzero fractional quantities such as `1.9` are rejected instead of being silently changed.

### Why this helps

Quantity values remain consistent across the application, reducing the chance of incorrect information reaching the comparison stage.

## 7. Improving Image Processing

### Problem with the original code

Some PDF drawings contain faint borders, low-contrast text, or small labels.

These features can be difficult to detect when the document is converted into an image for processing.

### Changes made

We improved image preprocessing by adding contrast normalization and using multiple thresholding methods.

We also improved checks for blank cells and added higher-resolution OCR retries for difficult product labels.

The updated logic reduces confidence when information is inferred rather than clearly recognized.

### Why this helps

The application has additional ways to process difficult images while making uncertain results easier to identify.

## 8. Improving Component Matching and Duplicate Handling

### Problem with the original code

The same component can appear in multiple production configurations, sometimes with different item numbers.

If the comparison relies too heavily on item numbers or descriptions, it may fail to recognize that two rows represent the same physical component.

Repeated pages and duplicate rows can also create incorrect comparison results.

### Changes made

We improved the comparison logic to prioritize complete component part numbers, including their prefixes.

We also added checks for duplicate rows, repeated pages, and conflicting component information.

These checks help distinguish genuinely different components from repeated records.

### Why this helps

The comparison process can identify shared components more consistently and detect differences between production configurations.

## 9. Improving the Review Interface

### Problem with the original code

The review interface sometimes displayed repeated production configurations separately or made it difficult to locate the corresponding information in the original PDF.

This could make manual verification confusing.

### Changes made

We updated the interface to group repeated production numbers, hide confirmed exclusions, and display clearer counts.

We also improved the Locate feature so it uses complete identifiers and page-specific source positions.

Edits and removals were updated to remain consistent with the displayed data.

### Why this helps

Users can review extracted information more easily and check uncertain values against the original drawing before accepting them.

## 10. Adding Regression Tests and Safer Changes

### Problem with the original development process

The extraction process contains several connected stages. Changing one stage can affect another, even when the original problem appears to be fixed.

Without regression tests, these side effects may not be noticed immediately.

### Changes made

We added automated tests for quantity mapping, component identity, duplicate handling, validation, and review behavior.

We also documented the latest hardening changes and included a restoration procedure for that group of updates.

### Why this helps

Future changes can be checked against known behaviors, and documented changes are easier to review or reverse when necessary.

## Conclusion

The improvements focused on making the original STCA application more reliable when processing different BOM formats.

The main changes involved flexible part number recognition, better quantity mapping, alternative text extraction, stronger validation, and improved component comparison.

Rather than assuming every PDF follows the same layout, the updated application can preserve uncertain information and provide more opportunities for manual review.

These improvements also provide useful information for future work on the semantic anchoring module, where extracted text must be interpreted and organized into meaningful BOM data.
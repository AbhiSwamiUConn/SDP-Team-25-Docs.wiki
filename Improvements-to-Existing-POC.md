## Overview

The existing Smart Tooling Changeover Assistant (STCA) proof of concept provided the foundation for our team's development throughout the semester.

The application extracts bill of materials (BOM) information from PDF drawings and helps technicians compare different production configurations.

Our work focused on extending the existing functionality to support additional drawing formats, improve data validation and support the user review process.

These changes were implemented in the `psai_app_TEST` version of the application. This allowed us to develop and test enhancements while preserving the original reference application. These changes are separate from the standalone OCR and semantic anchoring modules.

## 1. Improving Part Number Recognition

### Background

Engineering drawings can contain different part number formats, including prefixes, letters and revision markers. Recognizing complete part numbers is important for identifying components and comparing production configurations.

### Enhancements Implemented

- Extended recognition rules to support formats such as `1-480306-1`, `A123456-1` and `PN12345`.
- Refined the separation of revision markers from actual part numbers.
- Added checks to recover production numbers from drawing titles and partially recognized headers.
- Added checks to distinguish repeated drawing callouts from production numbers.

### Benefits

These changes support additional part number formats while preserving the complete identifiers needed for component comparison.

## 2. Improving Quantity Column Mapping

### Background

BOM drawings may contain several production configurations with different quantities for the same component. Some drawings may also contain production headers that are difficult to recognize.

### Enhancements Implemented

- Extended position-based mapping to identify physical quantity columns independently of their recognized production names.
- Used the locations of headers and quantities to determine their associations.
- Preserved unnamed quantity columns for manual review.
- Extended support for rotated layouts and different column positions.

### Benefits

These changes help maintain quantity alignment even when a production header requires further identification. Users can review unresolved columns before continuing.

## 3. Improving Obsolete Product Detection

### Background

Engineering drawings may identify inactive production configurations through obsolete annotations. These annotations can appear beside production numbers or elsewhere on the drawing with connecting lines.

### Enhancements Implemented

- Added separate tracking for production configuration status.
- Extended recognition to support inline obsolete labels and connecting annotations.
- Updated the backend to exclude confirmed obsolete configurations from active changeover comparisons.
- Preserved uncertain annotations for manual review.

### Benefits

The application can distinguish between active and obsolete configurations while allowing users to review uncertain cases.

## 4. Improving Component Table Extraction

### Background

The existing application uses image-processing techniques to identify table borders. Some engineering drawings contain different border styles or selectable PDF text that can provide additional positional information.

### Enhancements Implemented

- Added an alternative extraction method using PDF text positions.
- Grouped nearby text into rows and columns based on its location.
- Extended row validation to associate quantities with component identifiers.
- Supported tables containing optional item numbers and descriptions.

### Benefits

The additional extraction method complements the existing approach and supports documents with different table layouts and border styles.

## 5. Supporting Optional Component Descriptions

### Background

Some BOM drawings contain component part numbers and quantities without descriptions. These records can still provide useful information for production configuration comparisons.

### Enhancements Implemented

- Updated validation to accept otherwise complete component records without descriptions.
- Preserved blank description fields when descriptions were unavailable in the source document.
- Extended review and import functionality to support optional descriptions.

### Benefits

These changes preserve the information available in the original drawing while allowing valid component records to remain available for comparison.

## 6. Improving Quantity Validation

### Background

Component quantities may appear as whole numbers, decimal representations or simple numerical expressions. Consistent validation is important when processing these different formats.

### Enhancements Implemented

- Extended quantity validation across PDF extraction, CSV import, Excel import, the backend and the review interface.
- Supported whole-number representations such as `2.0`.
- Supported numerical expressions such as `24+6`.
- Rejected nonzero fractional quantities such as `1.9` rather than rounding them.

### Benefits

These changes help maintain consistent quantity information across the different ways data enters the application.

## 7. Improving Image Processing and Label Recovery

### Background

Engineering drawings can vary in resolution, contrast and text size. Additional preprocessing can help support the recognition of information in these documents.

### Enhancements Implemented

- Added contrast normalization and additional thresholding methods.
- Refined blank-cell detection.
- Extended focused OCR recovery for difficult production labels using higher-resolution processing.
- Preserved the existing rendering resolutions for general document processing.
- Kept uncertain labels available for manual review.

### Benefits

These changes provide additional support for drawings with different visual characteristics. Focused recovery allows specific labels to receive additional processing when needed.

## 8. Improving Component Matching and Duplicate Handling

### Background

The same component may appear under different item numbers across production configurations. Engineering drawings may also contain repeated pages or component records.

### Enhancements Implemented

- Extended component matching to prioritize complete part numbers, including their prefixes.
- Added checks for duplicate component rows and repeated pages.
- Added checks for conflicting component information.

### Benefits

These changes support consistent component identification while preserving meaningful differences between records during production configuration comparisons.

## 9. Improving the Review Interface

### Background

The existing review interface allows users to inspect extracted information before continuing with the changeover comparison. Multi-page drawings and repeated production configurations can benefit from additional organization.

### Enhancements Implemented

- Grouped repeated production numbers across pages.
- Updated the display of configuration counts and confirmed exclusions.
- Refined the Locate feature to use complete identifiers and page-specific source positions.
- Updated the handling of edits and removals to maintain consistency with the underlying data.
- Preserved unresolved columns and uncertain values for review.

### Benefits

These changes support the existing manual review process by helping users navigate extracted information and verify values against the original drawing.

## 10. Adding Regression Tests and Supporting Future Development

### Background

The STCA application contains several connected stages. Regression testing helps evaluate whether existing functionality continues to operate after development changes.

### Enhancements Implemented

- Added automated tests for quantity mapping, component identity, duplicate handling, validation and review behavior.
- Used document-based testing alongside automated tests.
- Documented development changes and included a restoration procedure for the associated updates.

### Benefits

These tests and documentation provide a reference for future development and help evaluate changes to the application.

## Conclusion

The existing STCA proof of concept provided a valuable starting point for our team's development.

Our enhancements focused on supporting additional BOM drawing formats through part number recognition, quantity mapping, component extraction, image processing and data validation.

We also extended the review functionality to support the verification of extracted information and the handling of uncertain values.

The knowledge gained through this work helped guide the development of reusable modules, particularly the semantic anchoring module.

These enhancements build upon the existing functionality and provide a foundation for future development.

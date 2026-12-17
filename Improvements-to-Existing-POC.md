# Improvements to Existing POC

## Overview

The existing Smart Tooling Changeover Assistant (STCA) proof of concept provided the foundation for our team's development throughout the semester.

The application extracts bill of materials (BOM) information from PDF drawings and helps technicians compare different production configurations. Engineering drawings can vary in their table layouts, part number formats and annotations.

Our work focused on extending the existing functionality to support a wider range of drawing formats. We also explored ways to improve extraction consistency, data validation and the user review process.

The enhancements described below were implemented in the `psai_app_TEST` version of the application. This provided a separate environment for development and testing while preserving the original reference application. These enhancements are separate from the standalone OCR and semantic anchoring modules developed by our team.

## 1. Improving Part Number Recognition

### Background

Production and component part numbers are important identifiers used throughout the application.

Engineering drawings may contain different numbering formats, including prefixes, letters and additional annotations. Some drawings also contain revision markers beside part numbers.

Supporting these variations is important because complete part numbers are used during component identification and production configuration comparison.

### Enhancements Implemented

We extended the existing recognition rules to support additional part number formats, including identifiers such as `1-480306-1`, `A123456-1`, and `PN12345`.

We also refined the process of separating revision markers from actual part numbers.

Additional checks were introduced to recover production numbers from drawing titles and partially recognized headers.

We included further checks to distinguish repeated drawing callouts from production part numbers.

### Benefits

These enhancements allow the application to support a wider range of part number formats while preserving the complete identifiers required for later stages of the comparison process.

## 2. Improving Quantity Column Mapping

### Background

BOM drawings may contain several production configurations. Each configuration can have a different quantity associated with the same component.

The existing application uses production headers as part of its quantity mapping process. Some drawing formats may contain headers that are partially visible or difficult to recognize.

These variations provided an opportunity to extend the existing mapping functionality.

### Enhancements Implemented

We expanded the position-based mapping logic to identify physical quantity columns independently of their recognized production names.

The application uses the locations of column headers and quantity values to determine which information belongs together.

We also introduced support for preserving unnamed quantity columns so their information remains available during review.

Additional enhancements support rotated layouts and quantity columns appearing in different positions within a table.

### Benefits

The application can retain quantity information even when a production header requires further identification.

Preserving physical column alignment helps maintain the relationship between quantities and their corresponding production configurations. Users can review unresolved columns before continuing with the comparison.

## 3. Improving Obsolete Product Detection

### Background

Engineering drawings may contain production configurations that are no longer active.

These configurations can be identified through obsolete annotations. Such annotations may appear directly beside a production number or elsewhere on the drawing with a connecting line.

Supporting these different annotation styles helps determine which configurations should be included in active changeover comparisons.

### Enhancements Implemented

We introduced separate tracking for production configuration status and extended the recognition of obsolete annotations.

The updated logic checks both inline labels and connecting lines associated with production identifiers.

We also extended the backend functionality to exclude confirmed obsolete configurations from active changeover data.

When an annotation requires further clarification, its status remains unresolved for manual review.

### Benefits

These enhancements provide additional support for distinguishing active and obsolete production configurations.

They also allow users to review uncertain annotations before deciding whether a configuration should be included in the comparison.

## 4. Improving Component Table Extraction

### Background

The existing application uses image-processing techniques to identify table borders and extract component information.

Engineering drawings can contain tables with different border styles. Some documents have thin or incomplete lines, while others contain selectable text that provides useful positional information.

These variations offer opportunities to use additional extraction methods alongside the existing approach.

### Enhancements Implemented

We introduced an alternative extraction method that uses the positions of text within a PDF.

This method groups nearby text into rows and columns based on its location. It complements the existing table-border detection process.

We also extended row grouping and validation to ensure that extracted quantities are associated with their corresponding component identifiers.

The updated logic supports tables containing optional item numbers and component descriptions.

### Benefits

The additional extraction method provides greater flexibility when processing different table formats.

It is particularly useful for documents containing selectable text and less clearly defined table borders. The application can use available positional information to recover structured component data.

## 5. Supporting Optional Component Descriptions

### Background

BOM drawings can differ in the amount of information they provide about each component.

Some documents contain part numbers and quantities without including component descriptions. These records can still provide the information required for production configuration comparisons.

We explored how the application could support these variations while preserving the information available in the source document.

### Enhancements Implemented

We updated the handling of optional descriptions so valid component records can be accepted without a description.

When a description is unavailable in the PDF, the corresponding field remains blank rather than containing a generated placeholder.

We also extended the review and import validation logic to support otherwise complete component records with optional descriptions.

### Benefits

This approach maintains consistency between the extracted data and the original engineering drawing.

Users can distinguish information provided by the source document from information that is unavailable. Valid component records remain available for further processing.

## 6. Improving Quantity Validation

### Background

Component quantities are essential to determining the differences between production configurations.

Quantity values may appear in several formats within engineering drawings and imported spreadsheets. These include whole numbers, decimal representations of whole numbers and simple numerical expressions.

Consistent validation across these formats is important for maintaining accurate comparison data.

### Enhancements Implemented

We extended quantity validation across PDF extraction, CSV import, Excel import, the backend and the review interface.

The updated rules support valid whole-number quantities, including representations such as `2.0` and expressions such as `24+6`.

Values containing nonzero fractional quantities, such as `1.9`, are rejected rather than converted into whole numbers.

### Benefits

These enhancements provide consistent quantity validation across the different ways information enters the application.

They also help maintain the accuracy of component quantities used during production configuration comparisons.

## 7. Improving Image Processing and Label Recovery

### Background

The visual quality of engineering drawings can vary depending on their format and resolution.

Some documents contain faint table borders, small labels or areas with limited contrast. These characteristics can influence the recognition of text and table structures.

The existing OCR engine provides a foundation for processing these documents. Additional preprocessing and focused recovery methods can extend its capabilities.

### Enhancements Implemented

We extended the image preprocessing functionality by introducing contrast normalization and additional thresholding methods.

We also refined blank-cell detection to help distinguish empty cells from cells containing difficult-to-recognize text.

The existing rendering resolutions were retained. We improved focused OCR recovery so difficult production labels could receive additional processing at a higher resolution.

When a label cannot be identified confidently, the information remains available for manual review.

### Benefits

These enhancements provide additional methods for processing drawings with different visual characteristics.

Focused recovery also helps limit unnecessary processing of the entire document. Uncertain information remains visible to users instead of being automatically assigned a value.

## 8. Improving Component Matching and Duplicate Handling

### Background

The same physical component may appear in several production configurations with different item numbers.

Engineering drawings may also contain repeated pages or component records. Correctly identifying the relationship between these records is important when determining which components are shared between configurations.

The complete component part number provides a useful identifier for this process.

### Enhancements Implemented

We extended the existing comparison logic to prioritize complete component part numbers, including their prefixes.

Additional checks were introduced for duplicate rows, repeated pages and conflicting component information.

These checks help distinguish repeated records from components that have different identifiers or characteristics.

### Benefits

The enhanced matching process supports more consistent identification of shared components across production configurations.

It also provides additional support for handling repeated information while preserving meaningful differences between components.

## 9. Improving the Review Interface

### Background

The existing review interface allows users to inspect extracted information before continuing with the changeover comparison.

Documents containing multiple pages or repeated production configurations can benefit from additional organization within the interface.

Providing a clear connection between extracted values and their locations in the source drawing also supports the verification process.

### Enhancements Implemented

We extended the interface to group repeated production numbers across pages, hide confirmed exclusions and display clearer counts.

We also refined the existing Locate feature to use complete identifiers and page-specific source positions.

The handling of edits and removals was updated to maintain consistency between the displayed information and the underlying data.

Unresolved columns and uncertain values remain available for users to inspect before confirming the extracted BOM information.

### Benefits

These enhancements make it easier for users to navigate extracted information and verify values against the original drawing.

They also support the existing manual review process by providing a clearer presentation of production configurations and their associated components.

## 10. Adding Regression Tests and Supporting Future Development

### Background

The STCA application contains several connected stages that contribute to the extraction and comparison process.

As new capabilities are introduced, it is important to ensure that existing functionality continues to operate as expected.

Regression testing provides a way to evaluate the behavior of individual features after development changes.

### Enhancements Implemented

We introduced additional automated tests covering quantity mapping, component identity, duplicate handling, validation and review behavior.

These tests were used alongside document-based testing to evaluate the enhancements made throughout the semester.

We also documented the latest development changes and included a restoration procedure for the associated updates.

### Benefits

The additional tests provide a reference for evaluating future changes to the application.

Documenting the enhancements also supports maintainability and helps future developers understand and build upon the work completed during this semester.

## Conclusion

The existing STCA proof of concept provided a valuable starting point for our team's development.

Our enhancements focused on extending its capabilities to support a wider range of BOM drawing formats. The main areas included part number recognition, quantity mapping, alternative extraction methods, image processing, data validation and component comparison.

We also extended the existing review functionality to help users verify extracted information and manage cases that require further clarification.

The knowledge gained through these enhancements provides useful guidance for the development of reusable modules, particularly the semantic anchoring module, where extracted text must be organized into meaningful BOM information.

This work contributes to the continued development of the STCA application while building upon the functionality established in the original proof of concept.
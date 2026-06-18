# Specimen Label Image Extraction Project

## Project Description

We are extracting specimen label information from a set of Ecdysis image URLs and organizing the results into a structured spreadsheet.

The original spreadsheet contains image links for UCSB-IZC specimens. Many of these images are not label images; some are wings, habitus images, or other specimen views. The first step is to identify which image URLs are **probable label images**, usually based on filename patterns such as `_lbs` or `_had_lbs`.

For each probable label image, the goal is to read the visible specimen label and extract key data into tabular fields.

## Target Fields

| Field              | Description                                                             |
| ------------------ | ----------------------------------------------------------------------- |
| `catalogNumber`    | UCSB-IZC catalog number, usually parsed from the URL or visible barcode |
| `scientificName`   | Taxon name, if present on the label                                     |
| `country`          | Country from the locality label                                         |
| `stateProvince`    | State or province                                                       |
| `county`           | County, if listed                                                       |
| `locality`         | Locality description                                                    |
| `decimalLatitude`  | Latitude, if present                                                    |
| `decimalLongitude` | Longitude, if present                                                   |
| `eventDate`        | Collection date                                                         |
| `recordedBy`       | Collector name                                                          |
| `verbatimLabel`    | Full readable label text                                                |
| `labelStatus`      | Whether the label was readable, missing, partial, or not a label image  |
| `notes`            | Any uncertainty or data-cleaning comments, including that transcription was done by AI                              |

## Label Status Categories

Images that do not contain readable labels should not be forced into the dataset. Instead, they should be flagged using a clear status value, such as:

* `no label visible`
* `not a label image`
* `unreadable`
* `partial label`
* `needs review`

## Workflow Summary

1. Start with the TSV of image URLs.
2. Parse the catalog number and filename from each URL.
3. Identify probable label images using filename patterns.
4. Download only the probable label images.
5. Review or OCR each label image.
6. Extract label text into structured fields.
7. Flag images without labels or unreadable labels.
8. Return a cleaned spreadsheet for database import or further review.

## Goal

The main goal is to convert specimen label information trapped in images into reusable structured data while keeping uncertainty visible.

The final output should be a spreadsheet with **one row per image or specimen**, depending on the cleanup stage, with the catalog number retained so the extracted label data can be joined back to the original image records or specimen database.

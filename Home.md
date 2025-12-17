**Project Title:** Automated Letter-Level Handwriting Analysis for Objective Assessment of Handwriting Components

**Authors:** Joseph Den T. Amores and Antonio Miguel C. Frias

**Affiliation:** MS Electronics Engineering – Computer Vision Capstone Project

***

## Project Overview
#### This project presents an end-to-end computer vision system for automated handwriting analysis based on the Minnesota Handwriting Assessment (MHA) framework. The system performs letter-level detection and classification to objectively identify handwriting errors related to legibility, form, alignment, size, and spacing.
#### The proposed pipeline integrates:
* Image preprocessing and enhancement
* Region-of-interest (ROI) extraction
* Letter-level detection using deep learning
* Handwriting component error classification
* Visual explainability of results
####This repository supports research reproducibility, journal submission, and future extensions for neurodevelopmental screening applications.

***

## Motivation and Project Goals
### Background
##### Handwriting assessment is a critical component of early education and clinical evaluation. Traditional tools such as the MHA rely on manual scoring, which is:
* Subjective
* Time-consuming
* Prone to inter-rater variability

### Project Goals
* Automate handwriting assessment using computer vision
* Reduce subjectivity in MHA scoring
* Enable fine-grained letter-level analysis
* Provide visual and interpretable outputs
***
## Dataset and Annotation
### Data Source
* Handwritten samples collected using the iSulat digital pen system
* Scanned handwritten worksheets aligned with MHA tasks

### Annotation Strategy
* Letter-level polygon annotation
* COCO format used for compatibility with detection frameworks

### Annotation Tools
* CVAT (Computer Vision Annotation Tool)
* Manual expert verification
***
## Preprocessing Pipeline
### Overview
##### The preprocessing stage standardizes handwriting images to improve robustness and consistency across samples.
### Steps:
* Grayscale conversion
* Contrast enhancement using CLAHE
* Noise removal (Non-local Means filtering)
* Adaptive thresholding
* Morphological operations
* Connected component filtering
* ROI cropping (handwriting-only region)
### Rationale
##### Each preprocessing step is designed to:
* Improve stroke visibility
* Suppress background noise
* Preserve fine motor characteristics
* Adaptive thresholding
* Maintain alignment with model expectations
***
## Handwriting Component Classification
### Target Components (MHA-Based)
* Legibility
* Form
* Alignment
* Size
* Spacing
### Classification Strategy
* Cropped letter images resized to fixed input size
* CNN-based multi-label classifier
* Binary prediction per handwriting component

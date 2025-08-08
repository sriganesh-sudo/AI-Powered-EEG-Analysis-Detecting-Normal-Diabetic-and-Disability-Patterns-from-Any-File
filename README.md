# AI-Powered EEG Analysis for Diabetic and Disability Detection

This project is an AI-assisted EEG analysis system designed to classify brainwave patterns from uploaded EEG data in multiple formats (images, PDFs). It detects normal, diabetic-related, and disability-related EEG abnormalities, providing both visual waveform comparison and chatbot-style textual feedback.

## Features

- Supports EEG input in **PNG, JPG, JPEG, PDF** formats
- Extracts 1D EEG waveform signals from images and PDF scans
- Compares uploaded EEG against reference waveforms for:
  - Normal brain activity
  - Diabetic-related neurological changes
  - Disability-related abnormalities
- Visualizes uploaded EEG alongside reference signals on combined graphs
- Provides numerical similarity scores and key waveform metrics
- Outputs chatbot-style summary text explaining results in simple language

## Installation

This project requires Python 3 and the following packages:

```bash
pip install numpy matplotlib pillow pymupdf google-colab

# AI-Powered Medical Information Extraction and ICD-10 Mapping

## Overview

This project uses OpenAI GPT models to extract structured medical information from unstructured clinical transcriptions.

The system extracts:

- Patient Age
- Medical Specialty
- Recommended Treatment / Procedure

It then maps the extracted treatment to an ICD-10 code and stores the results in a structured pandas DataFrame.

## Technologies

- Python
- OpenAI API
- Pandas
- JSON
- Jupyter Notebook

## API Key

- This project requires an OpenAI API key.
- Set your API key as an environment variable:
- OPENAI_API_KEY=your_api_key_here
- The API key is not included in this repository.

## Workflow

Medical Transcription
→ OpenAI Extraction
→ Structured Data
→ ICD-10 Mapping
→ DataFrame
→ CSV Export

## Output Fields

- age
- medical_specialty
- recommended_treatment
- icd_code

## Project Structure

```text
medical-nlp-project/
├── images/
│   └── medical.png
├── workspace/
│   ├── data/
│   │   └── transcriptions.csv
│   ├── output/
│   │   └── structured_medical_records.csv
│   ├── medical_information_extraction.ipynb
│   ├── README.md
│   └── requirements.txt
```

## Author

Alisha Bukhari



# Documentation: file.py

## File Metadata

- **Path**: `services/file.py`
- **Size**: 3681 bytes
- **Lines**: 118
- **Extension**: `.py`
- **Last Modified**: 2025-11-18T22:35:04.861395

## Original Source

```python
import os
from io import BufferedReader
from typing import Optional
from fastapi import UploadFile
import mimetypes
from PyPDF2 import PdfReader
import docx2txt
import csv
import pptx
from loguru import logger

from models.models import Document, DocumentMetadata


async def get_document_from_file(
    file: UploadFile, metadata: DocumentMetadata
) -> Document:
    extracted_text = await extract_text_from_form_file(file)

    doc = Document(text=extracted_text, metadata=metadata)

    return doc


def extract_text_from_filepath(filepath: str, mimetype: Optional[str] = None) -> str:
    """Return the text content of a file given its filepath."""

    if mimetype is None:
        # Get the mimetype of the file based on its extension
        mimetype, _ = mimetypes.guess_type(filepath)

    if not mimetype:
        if filepath.endswith(".md"):
            mimetype = "text/markdown"
        else:
            raise Exception("Unsupported file type")

    try:
        with open(filepath, "rb") as file:
            extracted_text = extract_text_from_file(file, mimetype)
    except Exception as e:
        logger.error(e)
        raise e

    return extracted_text


def extract_text_from_file(file: BufferedReader, mimetype: str) -> str:
    if mimetype == "application/pdf":
        # Extract text from pdf using PyPDF2
        reader = PdfReader(file)
        extracted_text = " ".join([page.extract_text() for page in reader.pages])
    elif mimetype == "text/plain" or mimetype == "text/markdown":
        # Read text from plain text file
        extracted_text = file.read().decode("utf-8")
    elif (
        mimetype
        == "application/vnd.openxmlformats-officedocument.wordprocessingml.document"
    ):
        # Extract text from docx using docx2txt
        extracted_text = docx2txt.process(file)
    elif mimetype == "text/csv":
        # Extract text from csv using csv module
        extracted_text = ""
        decoded_buffer = (line.decode("utf-8") for line in file)
        reader = csv.reader(decoded_buffer)
        for row in reader:
            extracted_text += " ".join(row) + "\n"
    elif (
        mimetype
        == "application/vnd.openxmlformats-officedocument.presentationml.presentation"
    ):
        # Extract text from pptx using python-pptx
        extracted_text = ""
        presentation = pptx.Presentation(file)
        for slide in presentation.slides:
            for shape in slide.shapes:
                if shape.has_text_frame:
                    for paragraph in shape.text_frame.paragraphs:
                        for run in paragraph.runs:
                            extracted_text += run.text + " "
                    extracted_text += "\n"
    else:
        # Unsupported file type
        raise ValueError("Unsupported file type: {}".format(mimetype))

    return extracted_text


# Extract text from a file based on its mimetype
async def extract_text_from_form_file(file: UploadFile):
    """Return the text content of a file."""
    # get the file body from the upload file object
    mimetype = file.content_type
    logger.info(f"mimetype: {mimetype}")
    logger.info(f"file.file: {file.file}")
    logger.info("file: ", file)

    file_stream = await file.read()

    temp_file_path = "/tmp/temp_file"

    # write the file to a temporary location
    with open(temp_file_path, "wb") as f:
        f.write(file_stream)

    try:
        extracted_text = extract_text_from_filepath(temp_file_path, mimetype)
    except Exception as e:
        logger.error(e)
        os.remove(temp_file_path)
        raise e

    # remove file from temp location
    os.remove(temp_file_path)

    return extracted_text

```

## High-Level Overview

This Python module defines code structures including classes and functions. It appears to be part of the application subsystem.

## Detailed Walkthrough

### Structure
- **Lines of Code**: 118
- **File Size**: 3681 bytes

### Functions Defined
- `get_document_from_file()`
- `extract_text_from_filepath()`
- `extract_text_from_file()`
- `extract_text_from_form_file()`

### Dependencies/Imports
- `os`
- `io`
- `typing`
- `fastapi`
- `mimetypes`
- `PyPDF2`
- `docx2txt`
- `csv`
- `pptx`
- `loguru`
- `models.models`

### Code Analysis

- Uses asynchronous/async programming patterns
- Includes error handling with exceptions
- Implements logging functionality
- Uses type hints for better code quality

## Usage Examples

Import and use: `from file import ClassName, function_name`

## Performance Considerations

- Asynchronous operations may improve I/O performance

## Security Notes

⚠️ Performs file operations - validate file paths to prevent directory traversal

## Related Files

- `io` (imported dependency)
- `fastapi` (imported dependency)
- `mimetypes` (imported dependency)
- `PyPDF2` (imported dependency)
- `docx2txt` (imported dependency)
- `csv` (imported dependency)
- `pptx` (imported dependency)
- `loguru` (imported dependency)
- [`tests/services/test_file.py`](tests/services/test_file.py) (potential test file)

## Testing

Corresponding test file may be located at: `tests/services/test_file.py`

Run tests: `pytest tests/`

---
*Generated by Repo Book Generator v1.0.0*
*Timestamp: 2025-11-18T22:37:52.528000Z*

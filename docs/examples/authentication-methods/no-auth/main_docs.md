# Documentation: main.py

## File Metadata

- **Path**: `examples/authentication-methods/no-auth/main.py`
- **Size**: 4199 bytes
- **Lines**: 145
- **Extension**: `.py`
- **Last Modified**: 2025-11-18T22:35:04.836395

## Original Source

```python
# This is a version of the main.py file found in ../../../server/main.py without authentication.
# Copy and paste this into the main file at ../../../server/main.py if you choose to use no authentication for your retrieval plugin.
from typing import Optional
import uvicorn
from fastapi import FastAPI, File, Form, HTTPException, Body, UploadFile
from fastapi.staticfiles import StaticFiles
from loguru import logger

from models.api import (
    DeleteRequest,
    DeleteResponse,
    QueryRequest,
    QueryResponse,
    UpsertRequest,
    UpsertResponse,
)
from datastore.factory import get_datastore
from services.file import get_document_from_file

from models.models import DocumentMetadata, Source


app = FastAPI()
app.mount("/.well-known", StaticFiles(directory=".well-known"), name="static")

# Create a sub-application, in order to access just the query endpoints in the OpenAPI schema, found at http://0.0.0.0:8000/sub/openapi.json when the app is running locally
sub_app = FastAPI(
    title="Retrieval Plugin API",
    description="A retrieval API for querying and filtering documents based on natural language queries and metadata",
    version="1.0.0",
    servers=[{"url": "https://your-app-url.com"}],
)
app.mount("/sub", sub_app)


@app.post(
    "/upsert-file",
    response_model=UpsertResponse,
)
async def upsert_file(
    file: UploadFile = File(...),
    metadata: Optional[str] = Form(None),
):
    try:
        metadata_obj = (
            DocumentMetadata.parse_raw(metadata)
            if metadata
            else DocumentMetadata(source=Source.file)
        )
    except:
        metadata_obj = DocumentMetadata(source=Source.file)

    document = await get_document_from_file(file, metadata_obj)

    try:
        ids = await datastore.upsert([document])
        return UpsertResponse(ids=ids)
    except Exception as e:
        logger.error(e)
        raise HTTPException(status_code=500, detail=f"str({e})")


@app.post(
    "/upsert",
    response_model=UpsertResponse,
)
async def upsert(
    request: UpsertRequest = Body(...),
):
    try:
        ids = await datastore.upsert(request.documents)
        return UpsertResponse(ids=ids)
    except Exception as e:
        logger.error(e)
        raise HTTPException(status_code=500, detail="Internal Service Error")


@app.post(
    "/query",
    response_model=QueryResponse,
)
async def query_main(
    request: QueryRequest = Body(...),
):
    try:
        results = await datastore.query(
            request.queries,
        )
        return QueryResponse(results=results)
    except Exception as e:
        logger.error(e)
        raise HTTPException(status_code=500, detail="Internal Service Error")


@sub_app.post(
    "/query",
    response_model=QueryResponse,
    description="Accepts search query objects with query and optional filter. Break down complex questions into sub-questions. Refine results by criteria, e.g. time / source, don't do this often. Split queries if ResponseTooLargeError occurs.",
)
async def query(
    request: QueryRequest = Body(...),
):
    try:
        results = await datastore.query(
            request.queries,
        )
        return QueryResponse(results=results)
    except Exception as e:
        logger.error(e)
        raise HTTPException(status_code=500, detail="Internal Service Error")


@app.delete(
    "/delete",
    response_model=DeleteResponse,
)
async def delete(
    request: DeleteRequest = Body(...),
):
    if not (request.ids or request.filter or request.delete_all):
        raise HTTPException(
            status_code=400,
            detail="One of ids, filter, or delete_all is required",
        )
    try:
        success = await datastore.delete(
            ids=request.ids,
            filter=request.filter,
            delete_all=request.delete_all,
        )
        return DeleteResponse(success=success)
    except Exception as e:
        logger.error(e)
        raise HTTPException(status_code=500, detail="Internal Service Error")


@app.on_event("startup")
async def startup():
    global datastore
    datastore = await get_datastore()


def start():
    uvicorn.run("server.main:app", host="0.0.0.0", port=8000, reload=True)

```

## High-Level Overview

This Python module defines code structures including classes and functions. It appears to be part of the data storage subsystem.

## Detailed Walkthrough

### Structure
- **Lines of Code**: 145
- **File Size**: 4199 bytes

### Functions Defined
- `upsert_file()`
- `upsert()`
- `query_main()`
- `query()`
- `delete()`
- `startup()`
- `start()`

### Dependencies/Imports
- `typing`
- `uvicorn`
- `fastapi`
- `fastapi.staticfiles`
- `loguru`
- `models.api`
- `datastore.factory`
- `services.file`
- `models.models`

### Code Analysis

- Uses asynchronous/async programming patterns
- Includes error handling with exceptions
- Implements logging functionality
- Uses type hints for better code quality

## Usage Examples

Import and use: `from main import ClassName, function_name`

## Performance Considerations

- Asynchronous operations may improve I/O performance

## Security Notes

No immediate security concerns identified. Always follow security best practices.

## Related Files

- `uvicorn` (imported dependency)
- `fastapi` (imported dependency)
- `fastapi.staticfiles` (imported dependency)
- `loguru` (imported dependency)
- `models.api` (imported dependency)
- `datastore.factory` (imported dependency)
- `services.file` (imported dependency)
- `models.models` (imported dependency)
- [`tests/examples/authentication-methods/no-auth/test_main.py`](tests/examples/authentication-methods/no-auth/test_main.py) (potential test file)

## Testing

Corresponding test file may be located at: `tests/examples/authentication-methods/no-auth/test_main.py`

Run tests: `pytest tests/`

---
*Generated by Repo Book Generator v1.0.0*
*Timestamp: 2025-11-18T22:37:52.528000Z*

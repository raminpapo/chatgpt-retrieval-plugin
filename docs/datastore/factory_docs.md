# Documentation: factory.py

## File Metadata

- **Path**: `datastore/factory.py`
- **Size**: 2778 bytes
- **Lines**: 82
- **Extension**: `.py`
- **Last Modified**: 2025-11-18T22:35:04.796394

## Original Source

```python
from datastore.datastore import DataStore
import os


async def get_datastore() -> DataStore:
    datastore = os.environ.get("DATASTORE")
    assert datastore is not None

    match datastore:
        case "chroma":
            from datastore.providers.chroma_datastore import ChromaDataStore

            return ChromaDataStore()
        case "llama":
            from datastore.providers.llama_datastore import LlamaDataStore

            return LlamaDataStore()

        case "pinecone":
            from datastore.providers.pinecone_datastore import PineconeDataStore

            return PineconeDataStore()
        case "weaviate":
            from datastore.providers.weaviate_datastore import WeaviateDataStore

            return WeaviateDataStore()
        case "milvus":
            from datastore.providers.milvus_datastore import MilvusDataStore

            return MilvusDataStore()
        case "zilliz":
            from datastore.providers.zilliz_datastore import ZillizDataStore

            return ZillizDataStore()
        case "redis":
            from datastore.providers.redis_datastore import RedisDataStore

            return await RedisDataStore.init()
        case "azurecosmosdb":
            from datastore.providers.azurecosmosdb_datastore import (
                AzureCosmosDBDataStore,
            )

            return await AzureCosmosDBDataStore.create()
        case "qdrant":
            from datastore.providers.qdrant_datastore import QdrantDataStore

            return QdrantDataStore()
        case "azuresearch":
            from datastore.providers.azuresearch_datastore import AzureSearchDataStore

            return AzureSearchDataStore()
        case "supabase":
            from datastore.providers.supabase_datastore import SupabaseDataStore

            return SupabaseDataStore()
        case "postgres":
            from datastore.providers.postgres_datastore import PostgresDataStore

            return PostgresDataStore()
        case "analyticdb":
            from datastore.providers.analyticdb_datastore import AnalyticDBDataStore

            return AnalyticDBDataStore()
        case "elasticsearch":
            from datastore.providers.elasticsearch_datastore import (
                ElasticsearchDataStore,
            )

            return ElasticsearchDataStore()
        case "mongodb":
            from datastore.providers.mongodb_atlas_datastore import (
                MongoDBAtlasDataStore,
            )

            return MongoDBAtlasDataStore()
        case _:
            raise ValueError(
                f"Unsupported vector database: {datastore}. "
                f"Try one of the following: llama, elasticsearch, pinecone, weaviate, milvus, zilliz, redis, azuresearch, or qdrant"
            )

```

## High-Level Overview

This Python module defines code structures including classes and functions. It appears to be part of the data storage subsystem.

## Detailed Walkthrough

### Structure
- **Lines of Code**: 82
- **File Size**: 2778 bytes

### Functions Defined
- `get_datastore()`

### Dependencies/Imports
- `datastore.datastore`
- `os`
- `datastore.providers.chroma_datastore`
- `datastore.providers.llama_datastore`
- `datastore.providers.pinecone_datastore`
- `datastore.providers.weaviate_datastore`
- `datastore.providers.milvus_datastore`
- `datastore.providers.zilliz_datastore`
- `datastore.providers.redis_datastore`
- `datastore.providers.azurecosmosdb_datastore`
- `datastore.providers.qdrant_datastore`
- `datastore.providers.azuresearch_datastore`
- `datastore.providers.supabase_datastore`
- `datastore.providers.postgres_datastore`
- `datastore.providers.analyticdb_datastore`
- `datastore.providers.elasticsearch_datastore`
- `datastore.providers.mongodb_atlas_datastore`

### Code Analysis

- Uses asynchronous/async programming patterns
- Includes error handling with exceptions
- Uses type hints for better code quality

## Usage Examples

Import and use: `from factory import ClassName, function_name`

## Performance Considerations

- Asynchronous operations may improve I/O performance

## Security Notes

No immediate security concerns identified. Always follow security best practices.

## Related Files

- `datastore.datastore` (imported dependency)
- `datastore.providers.chroma_datastore` (imported dependency)
- `datastore.providers.llama_datastore` (imported dependency)
- `datastore.providers.pinecone_datastore` (imported dependency)
- `datastore.providers.weaviate_datastore` (imported dependency)
- `datastore.providers.milvus_datastore` (imported dependency)
- `datastore.providers.zilliz_datastore` (imported dependency)
- `datastore.providers.redis_datastore` (imported dependency)
- `datastore.providers.azurecosmosdb_datastore` (imported dependency)
- [`tests/datastore/test_factory.py`](tests/datastore/test_factory.py) (potential test file)

## Testing

Corresponding test file may be located at: `tests/datastore/test_factory.py`

Run tests: `pytest tests/`

---
*Generated by Repo Book Generator v1.0.0*
*Timestamp: 2025-11-18T22:37:52.528000Z*

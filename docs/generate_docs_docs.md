# Documentation: generate_docs.py

## File Metadata

- **Path**: `generate_docs.py`
- **Size**: 17563 bytes
- **Lines**: 507
- **Extension**: `.py`
- **Last Modified**: 2025-11-18T22:37:44.171132

## Original Source

```python
#!/usr/bin/env python3
"""
World's Best Repo Book Generator and Index Builder
Generates comprehensive documentation for the entire repository.
"""

import os
import json
import hashlib
import re
from pathlib import Path
from datetime import datetime
from typing import Dict, List, Set, Tuple
from collections import defaultdict

# Configuration
REPO_ROOT = Path("/home/user/chatgpt-retrieval-plugin")
DOCS_ROOT = REPO_ROOT / "docs"
COMMIT_SHA = "b28ddce58474441da332d4e15c6dd60ddaa953ab"
GENERATOR_VERSION = "1.0.0"
TIMESTAMP = datetime.utcnow().isoformat() + "Z"

# File classification
BINARY_EXTENSIONS = {'.png', '.jpg', '.jpeg', '.gif', '.ico', '.pdf', '.zip', '.tar', '.gz', '.woff', '.woff2', '.ttf', '.eot'}
IGNORE_PATTERNS = {'.git', 'node_modules', '.venv', 'venv', '__pycache__', '.pyc'}
LARGE_FILE_THRESHOLD = 10 * 1024 * 1024  # 10MB

# Progress tracking
progress_log = []
stats = {
    "files_scanned": 0,
    "docs_created": 0,
    "bytes_written": 0,
    "words_estimated": 0,
    "errors": []
}

def should_ignore(path: Path) -> bool:
    """Check if path should be ignored."""
    parts = path.parts
    for pattern in IGNORE_PATTERNS:
        if pattern in parts:
            return True
    return False

def is_binary(path: Path) -> bool:
    """Check if file is binary."""
    if path.suffix.lower() in BINARY_EXTENSIONS:
        return True
    try:
        with open(path, 'r', encoding='utf-8') as f:
            f.read(512)
        return False
    except (UnicodeDecodeError, IsADirectoryError):
        return True

def read_file_safe(path: Path) -> Tuple[str, str]:
    """Read file safely, return (content, error)."""
    try:
        with open(path, 'r', encoding='utf-8') as f:
            content = f.read()
        return content, ""
    except Exception as e:
        return "", str(e)

def extract_keywords(content: str, filename: str) -> List[Tuple[str, str]]:
    """Extract keywords from content."""
    keywords = []

    # Python specific
    if filename.endswith('.py'):
        # Classes
        for match in re.finditer(r'class\s+(\w+)', content):
            keywords.append((match.group(1), f"Python class"))
        # Functions
        for match in re.finditer(r'def\s+(\w+)', content):
            keywords.append((match.group(1), f"Python function"))
        # Imports
        for match in re.finditer(r'from\s+([\w.]+)\s+import|import\s+([\w.]+)', content):
            module = match.group(1) or match.group(2)
            keywords.append((module, f"Python import"))

    # JavaScript/TypeScript
    elif filename.endswith(('.js', '.ts', '.jsx', '.tsx')):
        # Functions
        for match in re.finditer(r'function\s+(\w+)|const\s+(\w+)\s*=\s*\(', content):
            func = match.group(1) or match.group(2)
            keywords.append((func, f"JavaScript function"))
        # Classes
        for match in re.finditer(r'class\s+(\w+)', content):
            keywords.append((match.group(1), f"JavaScript class"))

    # YAML/JSON - extract keys
    elif filename.endswith(('.yaml', '.yml', '.json')):
        for match in re.finditer(r'"(\w+)"\s*:|(\w+)\s*:', content):
            key = match.group(1) or match.group(2)
            keywords.append((key, f"Configuration key"))

    # Generic identifiers (camelCase, snake_case, CONSTANTS)
    for match in re.finditer(r'\b([A-Z][a-z]+(?:[A-Z][a-z]+)+|[a-z]+_[a-z_]+|[A-Z_]{2,})\b', content):
        word = match.group(1)
        if len(word) > 3:  # Filter short words
            keywords.append((word, f"Identifier"))

    # Deduplicate while preserving order
    seen = set()
    unique_keywords = []
    for kw, desc in keywords:
        if kw not in seen:
            seen.add(kw)
            unique_keywords.append((kw, desc))

    return unique_keywords[:5000]  # Limit to 5000 keywords

def count_words(text: str) -> int:
    """Estimate word count."""
    return len(text.split())

def generate_file_docs(file_path: Path, rel_path: Path, content: str) -> str:
    """Generate comprehensive documentation for a single file."""
    filename = file_path.name
    file_size = file_path.stat().st_size

    # Analyze content
    lines = content.split('\n')
    line_count = len(lines)

    # Extract structural elements
    functions = re.findall(r'def\s+(\w+)', content) if filename.endswith('.py') else []
    classes = re.findall(r'class\s+(\w+)', content) if filename.endswith('.py') else []
    imports = re.findall(r'from\s+([\w.]+)\s+import|import\s+([\w.]+)', content) if filename.endswith('.py') else []

    # Prepare code block
    lang_hint = get_language_hint(filename)
    truncated_content = content if len(content) < 1000000 else content[:1000000] + "\n... (truncated, file too large)"
    last_modified = datetime.fromtimestamp(file_path.stat().st_mtime).isoformat()

    # Build documentation
    doc = f"""# Documentation: {filename}

## File Metadata

- **Path**: `{rel_path}`
- **Size**: {file_size} bytes
- **Lines**: {line_count}
- **Extension**: `{file_path.suffix}`
- **Last Modified**: {last_modified}

## Original Source

```{lang_hint}
{truncated_content}
```

## High-Level Overview

{generate_overview(filename, content, file_size)}

## Detailed Walkthrough

### Structure
- **Lines of Code**: {line_count}
- **File Size**: {file_size} bytes
"""

    if classes:
        doc += f"\n### Classes Defined\n"
        for cls in classes[:50]:  # Limit display
            doc += f"- `{cls}`\n"

    if functions:
        doc += f"\n### Functions Defined\n"
        for func in functions[:50]:  # Limit display
            doc += f"- `{func}()`\n"

    if imports:
        doc += f"\n### Dependencies/Imports\n"
        for imp in imports[:50]:
            module = imp[0] or imp[1]
            doc += f"- `{module}`\n"

    doc += f"""
### Code Analysis

{analyze_code(content, filename)}

## Usage Examples

{generate_usage_examples(filename, content)}

## Performance Considerations

{generate_performance_notes(filename, content)}

## Security Notes

{generate_security_notes(filename, content)}

## Related Files

{generate_related_files(rel_path, content)}

## Testing

{generate_testing_notes(rel_path, content)}

---
*Generated by Repo Book Generator v{GENERATOR_VERSION}*
*Timestamp: {TIMESTAMP}*
"""

    return doc

def get_language_hint(filename: str) -> str:
    """Get language hint for code blocks."""
    ext_map = {
        '.py': 'python',
        '.js': 'javascript',
        '.ts': 'typescript',
        '.jsx': 'jsx',
        '.tsx': 'tsx',
        '.md': 'markdown',
        '.yaml': 'yaml',
        '.yml': 'yaml',
        '.json': 'json',
        '.sh': 'bash',
        '.sql': 'sql',
        '.toml': 'toml',
        '.lock': 'text',
        '.txt': 'text'
    }
    ext = Path(filename).suffix.lower()
    return ext_map.get(ext, 'text')

def generate_overview(filename: str, content: str, size: int) -> str:
    """Generate high-level overview of the file."""
    if filename.endswith('.py'):
        if 'def ' in content or 'class ' in content:
            return f"This Python module defines code structures including classes and functions. It appears to be part of the {guess_module_purpose(filename, content)} subsystem."
        else:
            return "This Python file contains configuration, constants, or initialization code."
    elif filename.endswith(('.yaml', '.yml', '.json')):
        return "This is a configuration or data file in structured format."
    elif filename.endswith('.md'):
        return "This is a Markdown documentation file providing information and instructions."
    elif filename.endswith(('.sh', '.bash')):
        return "This is a shell script for automation or build tasks."
    elif filename in ('Dockerfile', 'Makefile'):
        return f"This is a {filename} for build and deployment automation."
    else:
        return f"This is a {Path(filename).suffix or 'text'} file ({size} bytes)."

def guess_module_purpose(filename: str, content: str) -> str:
    """Guess the purpose of a Python module."""
    if 'datastore' in filename.lower() or 'datastore' in content[:1000]:
        return "data storage"
    elif 'test' in filename.lower():
        return "testing"
    elif 'main' in filename.lower() or '__main__' in content:
        return "application entry point"
    elif 'api' in filename.lower() or 'router' in content:
        return "API/routing"
    elif 'service' in filename.lower():
        return "service layer"
    elif 'model' in filename.lower():
        return "data modeling"
    else:
        return "application"

def analyze_code(content: str, filename: str) -> str:
    """Analyze code structure and patterns."""
    analysis = []

    if filename.endswith('.py'):
        if 'async def' in content:
            analysis.append("- Uses asynchronous/async programming patterns")
        if 'import pytest' in content or 'from pytest' in content:
            analysis.append("- Contains pytest test cases")
        if '@dataclass' in content or '@pydantic' in content:
            analysis.append("- Uses data classes for structured data")
        if 'raise ' in content:
            analysis.append("- Includes error handling with exceptions")
        if 'logging' in content or 'logger' in content:
            analysis.append("- Implements logging functionality")
        if 'typing' in content or ': str' in content or '-> ' in content:
            analysis.append("- Uses type hints for better code quality")

    if not analysis:
        analysis.append("- Standard code structure")

    return '\n'.join(analysis)

def generate_usage_examples(filename: str, content: str) -> str:
    """Generate usage examples."""
    if 'if __name__' in content:
        return "This module can be run directly as a script. Check the `if __name__ == '__main__'` block for entry point."
    elif filename.startswith('test_'):
        return "This is a test file. Run with: `pytest " + filename + "`"
    elif filename.endswith('.py') and ('class ' in content or 'def ' in content):
        return f"Import and use: `from {filename[:-3]} import ClassName, function_name`"
    else:
        return "See inline comments and related documentation for usage."

def generate_performance_notes(filename: str, content: str) -> str:
    """Generate performance notes."""
    notes = []

    if 'async' in content:
        notes.append("- Asynchronous operations may improve I/O performance")
    if 'cache' in content.lower():
        notes.append("- Implements caching mechanisms")
    if 'batch' in content.lower():
        notes.append("- May use batching for efficiency")

    if not notes:
        return "No specific performance considerations identified. Follow general best practices."

    return '\n'.join(notes)

def generate_security_notes(filename: str, content: str) -> str:
    """Generate security notes."""
    concerns = []

    # Check for potential secrets
    if re.search(r'api[_-]?key|password|secret|token', content, re.IGNORECASE):
        concerns.append("⚠️ Contains references to API keys, passwords, or secrets - ensure these are not hardcoded")

    # Check for SQL
    if 'SELECT' in content and 'FROM' in content:
        concerns.append("⚠️ Contains SQL queries - ensure proper parameterization to prevent SQL injection")

    # Check for file operations
    if 'open(' in content or 'read(' in content or 'write(' in content:
        concerns.append("⚠️ Performs file operations - validate file paths to prevent directory traversal")

    # Check for subprocess
    if 'subprocess' in content or 'os.system' in content:
        concerns.append("⚠️ Executes system commands - validate inputs to prevent command injection")

    if not concerns:
        return "No immediate security concerns identified. Always follow security best practices."

    return '\n'.join(concerns)

def generate_related_files(rel_path: Path, content: str) -> str:
    """Generate related files list."""
    related = []

    # Extract imports to find related files
    imports = re.findall(r'from\s+([\w.]+)\s+import|import\s+([\w.]+)', content)
    for imp in imports[:10]:
        module = imp[0] or imp[1]
        if module and not module.startswith(('os', 'sys', 'typing', 'datetime', 'json')):
            # Try to resolve to relative path
            parts = module.split('.')
            related.append(f"- `{module}` (imported dependency)")

    # Check for test files
    if not str(rel_path).startswith('test'):
        test_path = Path('tests') / rel_path.parent / f"test_{rel_path.name}"
        related.append(f"- [`{test_path}`]({test_path}) (potential test file)")

    if not related:
        related.append("- No explicit related files detected")

    return '\n'.join(related[:10])

def generate_testing_notes(rel_path: Path, content: str) -> str:
    """Generate testing notes."""
    if str(rel_path).startswith('test'):
        return "This IS a test file. Run with pytest."

    test_file = Path('tests') / rel_path.parent / f"test_{rel_path.name}"
    return f"Corresponding test file may be located at: `{test_file}`\n\nRun tests: `pytest tests/`"

def generate_keyword_index(file_path: Path, rel_path: Path, content: str, keywords: List[Tuple[str, str]]) -> str:
    """Generate keyword index for a file."""
    doc_link = f"{file_path.stem}_docs.md"

    kw_doc = f"""# Keyword Index: {file_path.name}

**File**: `{rel_path}`
**Documentation**: [{doc_link}]({doc_link})

## Keywords (A-Z)

"""

    # Sort keywords alphabetically
    sorted_kw = sorted(keywords, key=lambda x: x[0].lower())

    current_letter = None
    for kw, desc in sorted_kw:
        first_letter = kw[0].upper()
        if first_letter != current_letter:
            current_letter = first_letter
            kw_doc += f"\n### {current_letter}\n\n"

        # Create anchor-safe version
        anchor = re.sub(r'[^a-zA-Z0-9-]', '', kw.lower())
        kw_doc += f"- **`{kw}`** - {desc} - [📄 View in docs]({doc_link})\n"

    kw_doc += f"\n---\n*{len(keywords)} keywords extracted*\n"

    return kw_doc

def process_file(file_path: Path) -> Dict:
    """Process a single file and generate documentation."""
    try:
        rel_path = file_path.relative_to(REPO_ROOT)

        # Skip if should ignore
        if should_ignore(rel_path):
            return {"status": "ignored", "path": str(rel_path)}

        # Check if binary
        if is_binary(file_path):
            return {"status": "binary", "path": str(rel_path), "size": file_path.stat().st_size}

        # Read content
        content, error = read_file_safe(file_path)
        if error:
            stats["errors"].append(f"Error reading {rel_path}: {error}")
            return {"status": "error", "path": str(rel_path), "error": error}

        stats["files_scanned"] += 1

        # Create output directory
        out_dir = DOCS_ROOT / rel_path.parent
        out_dir.mkdir(parents=True, exist_ok=True)

        # Generate documentation
        file_docs = generate_file_docs(file_path, rel_path, content)
        docs_path = out_dir / f"{file_path.stem}_docs.md"
        docs_path.write_text(file_docs, encoding='utf-8')
        stats["docs_created"] += 1
        stats["bytes_written"] += len(file_docs)
        stats["words_estimated"] += count_words(file_docs)

        # Generate keyword index
        keywords = extract_keywords(content, file_path.name)
        kw_docs = generate_keyword_index(file_path, rel_path, content, keywords)
        kw_path = out_dir / f"{file_path.stem}_kw.md"
        kw_path.write_text(kw_docs, encoding='utf-8')
        stats["docs_created"] += 1
        stats["bytes_written"] += len(kw_docs)

        return {
            "status": "success",
            "path": str(rel_path),
            "size": file_path.stat().st_size,
            "docs_path": str(docs_path.relative_to(DOCS_ROOT)),
            "kw_path": str(kw_path.relative_to(DOCS_ROOT)),
            "keywords_count": len(keywords)
        }

    except Exception as e:
        error_msg = f"Error processing {file_path}: {str(e)}"
        stats["errors"].append(error_msg)
        return {"status": "exception", "path": str(file_path), "error": str(e)}

def main():
    """Main execution."""
    print("🚀 Starting Repo Book Generator...")
    print(f"📁 Repository: {REPO_ROOT}")
    print(f"📄 Commit: {COMMIT_SHA}")
    print()

    # Scan all files
    all_files = []
    for root, dirs, files in os.walk(REPO_ROOT):
        # Remove ignored directories
        dirs[:] = [d for d in dirs if d not in IGNORE_PATTERNS]

        for file in files:
            file_path = Path(root) / file
            all_files.append(file_path)

    print(f"📊 Found {len(all_files)} files to process")
    print()

    # Process each file
    results = []
    for i, file_path in enumerate(all_files, 1):
        if i % 10 == 0:
            print(f"  Processing file {i}/{len(all_files)}...")
        result = process_file(file_path)
        results.append(result)
        progress_log.append(result)

    print(f"\n✅ Processed {len(results)} files")
    print(f"📝 Created {stats['docs_created']} documentation files")
    print(f"📊 Estimated {stats['words_estimated']:,} words")
    print(f"💾 Wrote {stats['bytes_written']:,} bytes")

    if stats['errors']:
        print(f"⚠️  {len(stats['errors'])} errors encountered")

    # Save progress log
    progress_path = DOCS_ROOT / ".progress.log"
    progress_path.write_text(json.dumps(progress_log, indent=2), encoding='utf-8')

    return results

if __name__ == "__main__":
    main()

```

## High-Level Overview

This Python module defines code structures including classes and functions. It appears to be part of the application entry point subsystem.

## Detailed Walkthrough

### Structure
- **Lines of Code**: 507
- **File Size**: 17563 bytes

### Functions Defined
- `should_ignore()`
- `is_binary()`
- `read_file_safe()`
- `extract_keywords()`
- `count_words()`
- `generate_file_docs()`
- `get_language_hint()`
- `generate_overview()`
- `guess_module_purpose()`
- `analyze_code()`
- `generate_usage_examples()`
- `generate_performance_notes()`
- `generate_security_notes()`
- `generate_related_files()`
- `generate_testing_notes()`
- `generate_keyword_index()`
- `process_file()`
- `main()`

### Dependencies/Imports
- `os`
- `json`
- `hashlib`
- `re`
- `pathlib`
- `datetime`
- `typing`
- `collections`
- `pytest`
- `ClassName`

### Code Analysis

- Uses asynchronous/async programming patterns
- Contains pytest test cases
- Uses data classes for structured data
- Includes error handling with exceptions
- Implements logging functionality
- Uses type hints for better code quality

## Usage Examples

This module can be run directly as a script. Check the `if __name__ == '__main__'` block for entry point.

## Performance Considerations

- Asynchronous operations may improve I/O performance
- Implements caching mechanisms
- May use batching for efficiency

## Security Notes

⚠️ Contains references to API keys, passwords, or secrets - ensure these are not hardcoded
⚠️ Contains SQL queries - ensure proper parameterization to prevent SQL injection
⚠️ Performs file operations - validate file paths to prevent directory traversal
⚠️ Executes system commands - validate inputs to prevent command injection

## Related Files

- `hashlib` (imported dependency)
- `re` (imported dependency)
- `pathlib` (imported dependency)
- `collections` (imported dependency)
- `pytest` (imported dependency)
- `ClassName` (imported dependency)
- [`tests/test_generate_docs.py`](tests/test_generate_docs.py) (potential test file)

## Testing

Corresponding test file may be located at: `tests/test_generate_docs.py`

Run tests: `pytest tests/`

---
*Generated by Repo Book Generator v1.0.0*
*Timestamp: 2025-11-18T22:37:52.528000Z*

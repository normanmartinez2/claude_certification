# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A Python package of document-related tools exposed to AI assistants through an MCP server (`mcp.server.fastmcp.FastMCP`, pinned to `mcp[cli]==1.8.0`). Document conversion uses `markitdown`.

## Commands

```bash
uv venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
uv pip install -e .                    # install in development mode
uv run main.py                         # start the MCP server
uv run pytest                          # run all tests
uv run pytest tests/test_document.py::TestBinaryDocumentToMarkdown::test_binary_document_to_markdown_with_pdf   # single test
```

No linter or build step is configured.

## Architecture

- `main.py` creates the `FastMCP("docs")` server and registers tools. It is the only place tools are wired up.
- `tools/` holds one module per tool group (`math.py`, `document.py`). Tools are plain Python functions with no MCP dependency, so they can be imported and unit-tested directly.
- `tools/document.py` has `binary_document_to_markdown(binary_data, file_type)`. It is tested in `tests/test_document.py` against the `.docx` and `.pdf` files in `tests/fixtures/`, but it is **not yet registered** in `main.py`. Only `add` is.

## Defining MCP tools

Define a tool as a plain function in `tools/`, then register it in `main.py`:

```python
mcp.tool()(my_function)
```

Describe parameters with pydantic `Field`, because FastMCP exposes the type hints, `Field` descriptions and docstring to the model as the tool schema:

```python
from pydantic import Field

def my_tool(
    param1: str = Field(description="Detailed description of this parameter"),
    param2: int = Field(description="Explain what this parameter does")
) -> ReturnType:
    """Comprehensive docstring here"""
```

The docstring should:

- Begin with a one-line summary
- Explain the functionality in detail
- Say when to use (and when not to use) the tool
- Include usage examples with expected input/output

`tools/math.py:add` is the reference example of this format.

## Conventions

- Always apply appropriate type annotations to function arguments (and return values).

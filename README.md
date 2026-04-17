# OpenViking Memory Plugin Fix

Fixed version of the OpenViking memory plugin for Hermes Agent.

## Bug Fixed

**Problem:** `viking_read()` called `abstract`/`overview` endpoints on **files**, but these endpoints only work on **directories**. This caused 500 errors when reading any file URI.

**Solution:** Added `stat()` check before choosing the API endpoint:
- If URI is a directory → abstract/overview/read all valid
- If URI is a file → only `read()` is valid

## Files

- `__init__.py` — Fixed plugin source code
- `plugin.yaml` — Plugin configuration

## Installation

Copy to your Hermes Agent plugin directory:
```bash
cp __init__.py ~/.hermes/hermes-agent/plugins/memory/openviking/
cp plugin.yaml ~/.hermes/hermes-agent/plugins/memory/openviking/
```

Then restart Hermes Agent.

# Vector Repository Documentation

## Overview

This directory contains comprehensive auto-generated documentation for the entire Vector repository.

## Structure

- **manifest.json** - Metadata about the documentation generation process
- **index.md** - Root index linking to all folder indices
- **keywords.md** - Global keyword index (A-Z)
- **comprehensive_book.md** - Complete documentation stitched into a single book
- **verification_report.md** - Verification and validation report

## Per-File Documentation

For each source file in the repository, you'll find:
- `<filename>_docs.md` - Comprehensive documentation with source code, analysis, and usage
- `<filename>_kw.md` - Extracted keywords and identifiers

## Per-Folder Documentation

For each directory, you'll find:
- `index.md` - Directory index listing files and subdirectories
- `doc.md` - Narrative documentation about the directory's purpose
- `sub.md` - Merged keyword index for the directory

## How to Navigate

1. Start with [index.md](index.md) to see the overall structure
2. Browse [keywords.md](keywords.md) to find specific topics
3. Read [comprehensive_book.md](comprehensive_book.md) for a complete walkthrough
4. Check [verification_report.md](verification_report.md) for generation statistics

## Regeneration

To regenerate or expand this documentation:

```bash
python3 generate_docs.py --resume
```

The `--resume` flag ensures the process picks up where it left off.

## Statistics

See [manifest.json](manifest.json) for detailed statistics about:
- Number of files processed
- Documentation files created
- Total words and bytes
- Checksums for verification

---
*Auto-generated documentation using Repo Book Generator*

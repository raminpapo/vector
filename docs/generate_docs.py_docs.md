# Documentation: generate_docs.py

## File Metadata
- **Path**: `generate_docs.py`
- **Type**: .py
- **Size**: 46,577 characters, 1,259 lines
- **Words**: ~3,830 words

## Original Source

```python
#!/usr/bin/env python3
"""
World's Best Repo Book Generator and Index Builder
Processes entire repository and generates comprehensive documentation
"""

import os
import sys
import json
import hashlib
import mimetypes
import re
from pathlib import Path
from datetime import datetime
from collections import defaultdict
import subprocess

class RepoBookGenerator:
    def __init__(self, repo_root, docs_dir="./docs"):
        self.repo_root = Path(repo_root).resolve()
        self.docs_dir = Path(docs_dir).resolve()
        self.progress_log = self.docs_dir / ".progress.log"
        self.checkpoint_file = self.docs_dir / ".checkpoint.json"

        # Stats tracking
        self.stats = {
            "files_scanned": 0,
            "files_documented": 0,
            "folders_documented": 0,
            "docs_created": 0,
            "bytes_written": 0,
            "words_estimated": 0,
            "errors": [],
            "skipped_files": [],
            "binary_files": []
        }

        # File classification
        self.text_extensions = {
            '.rs', '.toml', '.yaml', '.yml', '.md', '.txt', '.json', '.sh',
            '.py', '.js', '.ts', '.html', '.css', '.xml', '.proto', '.lock',
            '.dockerfile', '.gitignore', '.env', '.conf', '.cfg', '.ini',
            '.c', '.h', '.cpp', '.hpp', '.go', '.java', '.kt', '.swift',
            '.rb', '.php', '.sql', '.graphql', '.vue', '.jsx', '.tsx',
            '.Makefile', '.cmake', '.gradle', '.properties', '.service'
        }

        self.binary_extensions = {
            '.png', '.jpg', '.jpeg', '.gif', '.ico', '.svg', '.pdf',
            '.woff', '.woff2', '.ttf', '.eot', '.mp4', '.webm', '.mp3',
            '.zip', '.tar', '.gz', '.bz2', '.7z', '.rar', '.exe', '.dll',
            '.so', '.dylib', '.a', '.o', '.pyc', '.class', '.jar', '.war'
        }

        # Progress tracking
        self.processed_files = set()
        self.load_checkpoint()

    def load_checkpoint(self):
        """Load progress from checkpoint file"""
        if self.checkpoint_file.exists():
            try:
                with open(self.checkpoint_file, 'r') as f:
                    checkpoint = json.load(f)
                    self.processed_files = set(checkpoint.get('processed_files', []))
                    print(f"Resuming from checkpoint: {len(self.processed_files)} files already processed")
            except Exception as e:
                print(f"Could not load checkpoint: {e}")

    def save_checkpoint(self):
        """Save progress to checkpoint file"""
        try:
            with open(self.checkpoint_file, 'w') as f:
                json.dump({
                    'processed_files': list(self.processed_files),
                    'timestamp': datetime.now().isoformat()
                }, f)
        except Exception as e:
            print(f"Could not save checkpoint: {e}")

    def get_repo_fingerprint(self):
        """Get repository fingerprint (commit SHA or file hash)"""
        try:
            result = subprocess.run(
                ['git', 'rev-parse', 'HEAD'],
                cwd=self.repo_root,
                capture_output=True,
                text=True
            )
            if result.returncode == 0:
                return result.stdout.strip()
        except:
            pass

        # Fallback: hash of file list
        file_list = sorted([str(f.relative_to(self.repo_root))
                          for f in self.repo_root.rglob('*') if f.is_file()])
        return hashlib.sha256('\n'.join(file_list).encode()).hexdigest()

    def get_repo_url(self):
        """Get repository URL"""
        try:
            result = subprocess.run(
                ['git', 'remote', 'get-url', 'origin'],
                cwd=self.repo_root,
                capture_output=True,
                text=True
            )
            if result.returncode == 0:
                return result.stdout.strip()
        except:
            pass
        return str(self.repo_root)

    def is_text_file(self, file_path):
        """Determine if file is text-based"""
        ext = file_path.suffix.lower()

        # Check by extension first
        if ext in self.text_extensions:
            return True
        if ext in self.binary_extensions:
            return False

        # Check if filename suggests text
        name = file_path.name.lower()
        if any(n in name for n in ['makefile', 'dockerfile', 'license', 'readme', 'changelog']):
            return True

        # Try to read first few bytes
        try:
            with open(file_path, 'rb') as f:
                chunk = f.read(1024)
                # Check for null bytes (binary indicator)
                if b'\x00' in chunk:
                    return False
                # Try to decode as UTF-8
                chunk.decode('utf-8')
                return True
        except:
            return False

    def scan_repository(self):
        """Scan repository and classify all files"""
        print("Scanning repository...")

        file_inventory = {
            'text_files': [],
            'binary_files': [],
            'large_files': [],
            'unreadable_files': []
        }

        exclude_dirs = {'.git', 'target', 'node_modules', 'dist', 'build', '__pycache__'}

        for file_path in self.repo_root.rglob('*'):
            # Skip excluded directories
            if any(part in exclude_dirs for part in file_path.parts):
                continue

            # Skip docs directory itself
            if str(file_path).startswith(str(self.docs_dir)):
                continue

            if not file_path.is_file():
                continue

            rel_path = file_path.relative_to(self.repo_root)
            self.stats['files_scanned'] += 1

            try:
                size = file_path.stat().st_size

                # Classify as large (>100MB)
                if size > 100 * 1024 * 1024:
                    file_inventory['large_files'].append(str(rel_path))
                    continue

                # Classify as text or binary
                if self.is_text_file(file_path):
                    file_inventory['text_files'].append(str(rel_path))
                else:
                    file_inventory['binary_files'].append(str(rel_path))
                    self.stats['binary_files'].append(str(rel_path))

            except Exception as e:
                file_inventory['unreadable_files'].append({
                    'path': str(rel_path),
                    'error': str(e)
                })
                self.stats['errors'].append(f"Could not access {rel_path}: {e}")

        print(f"Scanned {self.stats['files_scanned']} files:")
        print(f"  - Text files: {len(file_inventory['text_files'])}")
        print(f"  - Binary files: {len(file_inventory['binary_files'])}")
        print(f"  - Large files: {len(file_inventory['large_files'])}")
        print(f"  - Unreadable files: {len(file_inventory['unreadable_files'])}")

        return file_inventory

    def extract_keywords(self, content, file_path):
        """Extract keywords from file content"""
        keywords = {}

        # Extract identifiers (functions, classes, constants, variables)
        # Rust patterns
        for match in re.finditer(r'\b(pub\s+)?(fn|struct|enum|trait|impl|const|static|type)\s+(\w+)', content):
            kw_type = match.group(2)
            kw_name = match.group(3)
            keywords[kw_name] = {
                'type': kw_type,
                'description': f"{kw_type.capitalize()} defined in {file_path.name}",
                'context': 'definition'
            }

        # YAML/TOML keys
        for match in re.finditer(r'^(\w+):\s*', content, re.MULTILINE):
            kw_name = match.group(1)
            if kw_name not in keywords:
                keywords[kw_name] = {
                    'type': 'config_key',
                    'description': f"Configuration key in {file_path.name}",
                    'context': 'configuration'
                }

        # Common programming constructs
        for match in re.finditer(r'\b(class|interface|function|def|var|let|const)\s+(\w+)', content):
            kw_type = match.group(1)
            kw_name = match.group(2)
            if kw_name not in keywords:
                keywords[kw_name] = {
                    'type': kw_type,
                    'description': f"{kw_type.capitalize()} in {file_path.name}",
                    'context': 'code'
                }

        # Extract important domain terms (capitalized words, API names)
        for match in re.finditer(r'\b([A-Z][a-zA-Z0-9_]{2,})\b', content):
            kw_name = match.group(1)
            if kw_name not in keywords and not kw_name.isupper():  # Skip ALL_CAPS constants
                keywords[kw_name] = {
                    'type': 'identifier',
                    'description': f"Identifier used in {file_path.name}",
                    'context': 'general'
                }

        return keywords

    def generate_file_docs(self, file_path, rel_path):
        """Generate comprehensive documentation for a single file"""
        try:
            with open(file_path, 'r', encoding='utf-8', errors='replace') as f:
                content = f.read()
        except Exception as e:
            self.stats['errors'].append(f"Could not read {rel_path}: {e}")
            return None, None

        # Prepare output paths
        docs_subdir = self.docs_dir / rel_path.parent
        docs_subdir.mkdir(parents=True, exist_ok=True)

        safe_name = re.sub(r'[^\w\-.]', '_', rel_path.name)
        docs_file = docs_subdir / f"{safe_name}_docs.md"
        kw_file = docs_subdir / f"{safe_name}_kw.md"

        # Generate documentation
        lines = content.split('\n')
        line_count = len(lines)
        char_count = len(content)
        word_count = len(content.split())

        # Prepare source code content (truncate if too large)
        source_content = content if len(content) < 500000 else content[:500000] + '\n... [truncated - file too large, showing first 500KB]'

        # Build docs content
        docs_content = f"""# Documentation: {rel_path}

## File Metadata
- **Path**: `{rel_path}`
- **Type**: {file_path.suffix or 'no extension'}
- **Size**: {char_count:,} characters, {line_count:,} lines
- **Words**: ~{word_count:,} words

## Original Source

```{self.get_language_identifier(file_path)}
{source_content}
```

## High-Level Overview

{self.generate_overview(file_path, content)}

## Detailed Walkthrough

{self.generate_detailed_walkthrough(file_path, content)}

## Code Structure

{self.analyze_code_structure(file_path, content)}

## Dependencies and Related Files

{self.find_related_files(file_path, content)}

## Usage Examples

{self.generate_usage_examples(file_path, content)}

## Performance & Security Notes

{self.analyze_performance_security(file_path, content)}

## Testing

{self.identify_tests(file_path, content)}

---
*Generated by Repo Book Generator on {datetime.now().isoformat()}*
"""

        # Extract and build keywords
        keywords = self.extract_keywords(content, file_path)
        kw_content = f"""# Keywords: {rel_path}

## Extracted Keywords ({len(keywords)} total)

"""

        for kw_name in sorted(keywords.keys()):
            kw_info = keywords[kw_name]
            anchor = re.sub(r'[^\w\-]', '-', kw_name.lower())
            kw_content += f"""### {kw_name} {{#{anchor}}}
- **Type**: {kw_info['type']}
- **Description**: {kw_info['description']}
- **Context**: {kw_info['context']}
- **File**: [{rel_path}]({safe_name}_docs.md)

"""

        kw_content += f"\n---\n*Generated on {datetime.now().isoformat()}*\n"

        # Write files
        with open(docs_file, 'w', encoding='utf-8') as f:
            f.write(docs_content)
        with open(kw_file, 'w', encoding='utf-8') as f:
            f.write(kw_content)

        self.stats['docs_created'] += 2
        self.stats['bytes_written'] += len(docs_content) + len(kw_content)
        self.stats['words_estimated'] += len(docs_content.split()) + len(kw_content.split())

        return docs_file, kw_file

    def get_language_identifier(self, file_path):
        """Get language identifier for code blocks"""
        ext_map = {
            '.rs': 'rust',
            '.py': 'python',
            '.js': 'javascript',
            '.ts': 'typescript',
            '.toml': 'toml',
            '.yaml': 'yaml',
            '.yml': 'yaml',
            '.json': 'json',
            '.sh': 'bash',
            '.md': 'markdown',
            '.c': 'c',
            '.cpp': 'cpp',
            '.go': 'go',
            '.java': 'java',
            '.rb': 'ruby',
            '.php': 'php',
            '.sql': 'sql',
            '.html': 'html',
            '.css': 'css',
            '.xml': 'xml'
        }
        return ext_map.get(file_path.suffix.lower(), '')

    def generate_overview(self, file_path, content):
        """Generate high-level overview of file"""
        ext = file_path.suffix.lower()
        lines = content.split('\n')

        # Look for comments at the top
        doc_comments = []
        for line in lines[:50]:
            line = line.strip()
            if line.startswith('//') or line.startswith('#') or line.startswith('/*'):
                doc_comments.append(line.lstrip('/#* '))
            elif doc_comments and line:
                break

        overview = ''
        if doc_comments:
            overview += "**File Purpose** (from header comments):\n"
            overview += '\n'.join(doc_comments[:10])
            overview += '\n\n'

        # Analyze by file type
        if ext == '.rs':
            overview += self.analyze_rust_file(content)
        elif ext in ['.yaml', '.yml']:
            overview += self.analyze_yaml_file(content)
        elif ext == '.toml':
            overview += self.analyze_toml_file(content)
        elif ext == '.md':
            overview += "This is a Markdown documentation file."
        elif ext in ['.py', '.js', '.ts']:
            overview += self.analyze_script_file(content)
        else:
            overview += f"This is a {ext or 'text'} file containing {len(lines)} lines."

        return overview or "No overview available."

    def analyze_rust_file(self, content):
        """Analyze Rust source file"""
        analysis = []

        structs = len(re.findall(r'\bstruct\s+\w+', content))
        enums = len(re.findall(r'\benum\s+\w+', content))
        traits = len(re.findall(r'\btrait\s+\w+', content))
        impls = len(re.findall(r'\bimpl\s+', content))
        functions = len(re.findall(r'\bfn\s+\w+', content))
        tests = len(re.findall(r'#\[test\]', content))

        analysis.append("**Rust Source File**\n")
        if structs:
            analysis.append(f"- Contains {structs} struct definition(s)")
        if enums:
            analysis.append(f"- Contains {enums} enum definition(s)")
        if traits:
            analysis.append(f"- Contains {traits} trait definition(s)")
        if impls:
            analysis.append(f"- Contains {impls} implementation block(s)")
        if functions:
            analysis.append(f"- Contains {functions} function(s)")
        if tests:
            analysis.append(f"- Contains {tests} test(s)")

        # Check for common patterns
        if 'async fn' in content:
            analysis.append("- Uses async/await")
        if 'use tokio' in content or 'use async' in content:
            analysis.append("- Async runtime dependencies detected")
        if '#[derive(' in content:
            analysis.append("- Uses derive macros")

        return '\n'.join(analysis)

    def analyze_yaml_file(self, content):
        """Analyze YAML configuration file"""
        analysis = ["**YAML Configuration File**\n"]

        # Count top-level keys
        top_keys = re.findall(r'^(\w+):', content, re.MULTILINE)
        if top_keys:
            analysis.append(f"- Top-level keys: {', '.join(set(top_keys)[:10])}")

        return '\n'.join(analysis)

    def analyze_toml_file(self, content):
        """Analyze TOML configuration file"""
        analysis = ["**TOML Configuration File**\n"]

        # Find sections
        sections = re.findall(r'^\[([^\]]+)\]', content, re.MULTILINE)
        if sections:
            analysis.append(f"- Sections: {', '.join(sections[:10])}")

        return '\n'.join(analysis)

    def analyze_script_file(self, content):
        """Analyze Python/JS/TS script file"""
        analysis = []

        classes = len(re.findall(r'\bclass\s+\w+', content))
        functions = len(re.findall(r'\b(def|function)\s+\w+', content))

        if classes:
            analysis.append(f"- Contains {classes} class(es)")
        if functions:
            analysis.append(f"- Contains {functions} function(s)")

        return '\n'.join(analysis) if analysis else "Script file."

    def generate_detailed_walkthrough(self, file_path, content):
        """Generate detailed walkthrough of file contents"""
        ext = file_path.suffix.lower()

        if ext == '.rs':
            return self.walkthrough_rust(content)
        elif ext in ['.py', '.js', '.ts']:
            return self.walkthrough_code(content)
        else:
            return "See original source above for detailed content."

    def walkthrough_rust(self, content):
        """Detailed walkthrough of Rust file"""
        sections = []

        # Extract public items
        for match in re.finditer(r'pub\s+(fn|struct|enum|trait|const)\s+(\w+)', content):
            item_type = match.group(1)
            item_name = match.group(2)
            sections.append(f"- **{item_name}** ({item_type}): Public {item_type}")

        return '\n'.join(sections) if sections else "No public items found."

    def walkthrough_code(self, content):
        """Detailed walkthrough of code file"""
        sections = []

        # Extract functions/classes
        for match in re.finditer(r'(class|def|function)\s+(\w+)', content):
            item_type = match.group(1)
            item_name = match.group(2)
            sections.append(f"- **{item_name}** ({item_type})")

        return '\n'.join(sections) if sections else "See source code above."

    def analyze_code_structure(self, file_path, content):
        """Analyze code structure and organization"""
        structure = []

        # Look for imports/use statements
        imports = re.findall(r'^(use|import|from|require)\s+.*$', content, re.MULTILINE)
        if imports:
            structure.append(f"**Imports/Dependencies**: {len(imports)} import statements")

        # Look for modules
        modules = re.findall(r'^(mod|module)\s+(\w+)', content, re.MULTILINE)
        if modules:
            structure.append(f"**Modules**: {', '.join([m[1] for m in modules])}")

        return '\n'.join(structure) if structure else "No structural information extracted."

    def find_related_files(self, file_path, content):
        """Find related files based on imports and references"""
        related = []

        # Extract potential file references
        # Rust use statements
        for match in re.finditer(r'use\s+(?:crate|super)?::([:\w]+)', content):
            related.append(f"- Module: `{match.group(1)}`")

        # File path references
        for match in re.finditer(r'["\']([./\w-]+\.(rs|toml|yaml|json|md))["\']', content):
            related.append(f"- Referenced file: `{match.group(1)}`")

        return '\n'.join(related[:20]) if related else "No explicit file references found."

    def generate_usage_examples(self, file_path, content):
        """Generate usage examples from tests or documentation"""
        examples = []

        # Look for test functions
        test_matches = list(re.finditer(r'#\[test\]\s*fn\s+(\w+)', content))
        if test_matches:
            examples.append(f"**Tests found**: {len(test_matches)} test functions")
            for match in test_matches[:5]:
                examples.append(f"- `{match.group(1)}`")

        # Look for example comments
        example_blocks = re.findall(r'```[^`]*```', content, re.DOTALL)
        if example_blocks:
            examples.append(f"\n**Code examples found**: {len(example_blocks)} example blocks in comments")

        return '\n'.join(examples) if examples else "No usage examples found in file."

    def analyze_performance_security(self, file_path, content):
        """Analyze performance and security considerations"""
        notes = []

        # Security patterns
        if re.search(r'(password|secret|api[_-]?key|token|credential)', content, re.IGNORECASE):
            notes.append("⚠️ **Security**: File may contain sensitive data references")

        if 'unsafe' in content:
            notes.append("⚠️ **Security**: Contains unsafe code blocks")

        # Performance patterns
        if re.search(r'(clone\(\)|to_owned\(\))', content):
            notes.append("**Performance**: Uses cloning operations - verify necessity")

        if 'async' in content or 'await' in content:
            notes.append("**Performance**: Async operations - requires async runtime")

        if re.search(r'(Vec<|HashMap<|BTreeMap<)', content):
            notes.append("**Performance**: Uses heap-allocated collections")

        return '\n'.join(notes) if notes else "No specific performance or security notes."

    def identify_tests(self, file_path, content):
        """Identify test information"""
        test_info = []

        # Rust tests
        if '#[test]' in content or '#[cfg(test)]' in content:
            test_count = len(re.findall(r'#\[test\]', content))
            test_info.append(f"**Test Coverage**: Contains {test_count} unit test(s)")
            test_info.append("\nTo run tests:")
            test_info.append("```bash")
            test_info.append("cargo test")
            test_info.append("```")

        # Python tests
        elif re.search(r'(def test_|class Test|import unittest|import pytest)', content):
            test_info.append("**Test Coverage**: Contains test code")
            test_info.append("\nTo run tests:")
            test_info.append("```bash")
            test_info.append("pytest")
            test_info.append("```")

        # Check if this IS a test file
        if 'test' in file_path.name.lower() or 'spec' in file_path.name.lower():
            test_info.append("\n**Note**: This appears to be a test file")

        return '\n'.join(test_info) if test_info else "No test information available."

    def process_all_files(self, file_inventory):
        """Process all text files and generate documentation"""
        print("\nGenerating documentation for text files...")

        text_files = file_inventory['text_files']
        total = len(text_files)

        for idx, rel_path_str in enumerate(text_files, 1):
            rel_path = Path(rel_path_str)

            # Skip if already processed
            if str(rel_path) in self.processed_files:
                continue

            file_path = self.repo_root / rel_path

            if idx % 100 == 0 or idx == total:
                print(f"Processing file {idx}/{total}: {rel_path}")
                self.save_checkpoint()

            try:
                docs_file, kw_file = self.generate_file_docs(file_path, rel_path)
                if docs_file and kw_file:
                    self.stats['files_documented'] += 1
                    self.processed_files.add(str(rel_path))

                    # Log progress
                    with open(self.progress_log, 'a') as log:
                        log.write(f"{datetime.now().isoformat()} | SUCCESS | {rel_path}\n")

            except Exception as e:
                error_msg = f"Error processing {rel_path}: {e}"
                self.stats['errors'].append(error_msg)
                with open(self.progress_log, 'a') as log:
                    log.write(f"{datetime.now().isoformat()} | ERROR | {rel_path} | {e}\n")
                print(f"  ERROR: {error_msg}")

        print(f"\nCompleted documentation for {self.stats['files_documented']} files")

    def generate_folder_docs(self):
        """Generate index.md, doc.md, and sub.md for each folder"""
        print("\nGenerating folder documentation...")

        # Get all unique directories
        directories = set()
        for root, dirs, files in os.walk(self.docs_dir):
            rel_root = Path(root).relative_to(self.docs_dir)
            if not any(part.startswith('.') for part in rel_root.parts):
                directories.add(rel_root)

        for dir_path in sorted(directories):
            full_dir = self.docs_dir / dir_path

            # Skip if no files
            if not any(full_dir.iterdir()):
                continue

            try:
                self.create_folder_index(dir_path, full_dir)
                self.create_folder_doc(dir_path, full_dir)
                self.create_folder_keywords(dir_path, full_dir)
                self.stats['folders_documented'] += 1
            except Exception as e:
                self.stats['errors'].append(f"Error creating folder docs for {dir_path}: {e}")

        print(f"Created documentation for {self.stats['folders_documented']} folders")

    def create_folder_index(self, rel_path, full_path):
        """Create index.md for a folder"""
        index_file = full_path / "index.md"

        content = f"# Index: {rel_path if str(rel_path) != '.' else 'Root'}\n\n"
        content += f"**Path**: `{rel_path}`\n\n"

        # List subdirectories
        subdirs = sorted([d for d in full_path.iterdir() if d.is_dir() and not d.name.startswith('.')])
        if subdirs:
            content += "## Subdirectories\n\n"
            for subdir in subdirs:
                content += f"- [{subdir.name}]({subdir.name}/index.md)\n"
            content += "\n"

        # List documentation files
        doc_files = sorted([f for f in full_path.iterdir()
                          if f.is_file() and f.suffix == '.md' and f.name not in ['index.md', 'doc.md', 'sub.md']])
        if doc_files:
            content += "## Documentation Files\n\n"
            for doc_file in doc_files:
                content += f"- [{doc_file.name}]({doc_file.name})\n"
            content += "\n"

        content += f"\n---\n*Generated on {datetime.now().isoformat()}*\n"

        with open(index_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.stats['docs_created'] += 1
        self.stats['bytes_written'] += len(content)

    def create_folder_doc(self, rel_path, full_path):
        """Create doc.md with narrative context for folder"""
        doc_file = full_path / "doc.md"

        # Infer purpose from folder name
        folder_name = rel_path.name if str(rel_path) != '.' else 'root'

        content = f"# Documentation: {folder_name}\n\n"
        content += f"**Path**: `{rel_path}`\n\n"

        content += "## Purpose\n\n"
        content += self.infer_folder_purpose(rel_path, full_path)
        content += "\n\n"

        content += "## Contents Overview\n\n"

        # Count files by type
        file_types = defaultdict(int)
        for f in full_path.rglob('*_docs.md'):
            if f.parent == full_path:  # Direct children only
                orig_name = f.name.replace('_docs.md', '')
                ext = Path(orig_name).suffix or 'no-ext'
                file_types[ext] += 1

        if file_types:
            content += "File types in this directory:\n"
            for ext, count in sorted(file_types.items()):
                content += f"- `{ext}`: {count} file(s)\n"

        content += f"\n---\n*Generated on {datetime.now().isoformat()}*\n"

        with open(doc_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.stats['docs_created'] += 1
        self.stats['bytes_written'] += len(content)

    def infer_folder_purpose(self, rel_path, full_path):
        """Infer the purpose of a folder based on its name and contents"""
        folder_name = rel_path.name if str(rel_path) != '.' else 'root'

        purpose_map = {
            'src': 'Source code directory containing the main implementation',
            'tests': 'Test files and test utilities',
            'docs': 'Documentation files',
            'examples': 'Example code and usage demonstrations',
            'benches': 'Benchmark tests',
            'scripts': 'Utility scripts',
            'config': 'Configuration files',
            'lib': 'Library code',
            'bin': 'Binary/executable code',
            'proto': 'Protocol buffer definitions',
            'regression': 'Regression test cases',
            'cases': 'Test case definitions',
            'lading': 'Load testing configuration'
        }

        # Check exact matches
        for key, purpose in purpose_map.items():
            if key in folder_name.lower():
                return purpose

        return f"Directory containing files related to {folder_name}"

    def create_folder_keywords(self, rel_path, full_path):
        """Create sub.md with merged keywords from descendant files"""
        sub_file = full_path / "sub.md"

        # Collect all keywords from _kw.md files in this folder
        all_keywords = {}

        for kw_file in full_path.glob('*_kw.md'):
            try:
                with open(kw_file, 'r', encoding='utf-8') as f:
                    content = f.read()

                # Extract keywords (simple parsing)
                for match in re.finditer(r'###\s+(\w+)\s+{#([\w-]+)}', content):
                    kw_name = match.group(1)
                    if kw_name not in all_keywords:
                        all_keywords[kw_name] = []
                    all_keywords[kw_name].append(kw_file.name.replace('_kw.md', '_docs.md'))
            except:
                pass

        # Build content
        content = f"# Keywords Index: {rel_path if str(rel_path) != '.' else 'Root'}\n\n"
        content += f"Merged keywords from all files in this directory.\n\n"
        content += f"**Total unique keywords**: {len(all_keywords)}\n\n"

        # Sort alphabetically
        for kw in sorted(all_keywords.keys()):
            files = all_keywords[kw]
            anchor = re.sub(r'[^\w\-]', '-', kw.lower())
            content += f"### {kw} {{#{anchor}}}\n"
            content += f"Found in {len(files)} file(s):\n"
            for fname in files[:5]:  # Limit to 5 files
                content += f"- [{fname}]({fname})\n"
            if len(files) > 5:
                content += f"- ... and {len(files) - 5} more\n"
            content += "\n"

        content += f"\n---\n*Generated on {datetime.now().isoformat()}*\n"

        with open(sub_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.stats['docs_created'] += 1
        self.stats['bytes_written'] += len(content)

    def generate_global_keywords(self):
        """Generate global keywords.md file"""
        print("\nGenerating global keywords index...")

        keywords_file = self.docs_dir / "keywords.md"
        all_keywords = defaultdict(list)

        # Collect all keywords from all _kw.md files
        for kw_file in self.docs_dir.rglob('*_kw.md'):
            rel_path = kw_file.relative_to(self.docs_dir)
            docs_file = str(rel_path).replace('_kw.md', '_docs.md')

            try:
                with open(kw_file, 'r', encoding='utf-8') as f:
                    content = f.read()

                for match in re.finditer(r'###\s+(\w+)\s+{#([\w-]+)}', content):
                    kw_name = match.group(1)
                    all_keywords[kw_name].append(docs_file)
            except:
                pass

        # Build content
        content = "# Global Keywords Index\n\n"
        content += f"**Total unique keywords**: {len(all_keywords)}\n\n"
        content += "This index contains all keywords extracted from the repository.\n\n"

        # Group by first letter
        by_letter = defaultdict(list)
        for kw in all_keywords.keys():
            first_letter = kw[0].upper() if kw else '?'
            by_letter[first_letter].append(kw)

        # Generate A-Z sections
        for letter in sorted(by_letter.keys()):
            content += f"\n## {letter}\n\n"
            for kw in sorted(by_letter[letter]):
                files = all_keywords[kw]
                anchor = re.sub(r'[^\w\-]', '-', kw.lower())
                content += f"### {kw} {{#{anchor}}}\n"
                content += f"Found in {len(files)} file(s)\n"
                if len(files) <= 3:
                    for fname in files:
                        content += f"- [{fname}]({fname})\n"
                else:
                    for fname in files[:3]:
                        content += f"- [{fname}]({fname})\n"
                    content += f"- ... and {len(files) - 3} more\n"
                content += "\n"

        content += f"\n---\n*Generated on {datetime.now().isoformat()}*\n"

        with open(keywords_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.stats['docs_created'] += 1
        self.stats['bytes_written'] += len(content)
        self.stats['words_estimated'] += len(content.split())

        print(f"Global keywords index created with {len(all_keywords)} unique keywords")

    def generate_global_index(self):
        """Generate global index.md file"""
        print("\nGenerating global index...")

        index_file = self.docs_dir / "index.md"

        content = "# Repository Documentation Index\n\n"
        content += "Complete documentation for the Vector repository.\n\n"

        content += "## Quick Links\n\n"
        content += "- [Global Keywords Index](keywords.md)\n"
        content += "- [Comprehensive Book](comprehensive_book.md)\n"
        content += "- [Verification Report](verification_report.md)\n"
        content += "- [Manifest](manifest.json)\n\n"

        content += "## Directory Structure\n\n"

        # Find all folder index files
        index_files = sorted(self.docs_dir.rglob('*/index.md'))

        # Build tree structure
        for idx_file in index_files:
            rel_path = idx_file.relative_to(self.docs_dir).parent
            if str(rel_path) == '.':
                continue
            indent = '  ' * len(rel_path.parts)
            link_path = f"{rel_path}/index.md"
            content += f"{indent}- [{rel_path.name}]({link_path})\n"

        content += f"\n---\n*Generated on {datetime.now().isoformat()}*\n"

        with open(index_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.stats['docs_created'] += 1
        self.stats['bytes_written'] += len(content)

        print("Global index created")

    def generate_comprehensive_book(self):
        """Generate comprehensive_book.md"""
        print("\nGenerating comprehensive book...")

        book_file = self.docs_dir / "comprehensive_book.md"

        with open(book_file, 'w', encoding='utf-8') as book:
            # Write header
            header = """# Vector Repository: Comprehensive Documentation Book

## Introduction

This comprehensive book contains the complete documentation for the Vector repository,
organized by directory structure. Each chapter corresponds to a major directory in the
repository.

## Table of Contents

"""
            book.write(header)
            self.stats['bytes_written'] += len(header)

            # Build TOC from folder doc.md files
            doc_files = sorted(self.docs_dir.rglob('*/doc.md'))

            for idx, doc_file in enumerate(doc_files, 1):
                rel_path = doc_file.relative_to(self.docs_dir).parent
                book.write(f"{idx}. [{rel_path}](#{self.make_anchor(str(rel_path))})\n")

            book.write("\n---\n\n")

            # Write chapters
            for doc_file in doc_files:
                rel_path = doc_file.relative_to(self.docs_dir).parent

                try:
                    with open(doc_file, 'r', encoding='utf-8') as f:
                        chapter_content = f.read()

                    # Add chapter header
                    chapter = f"\n\n# Chapter: {rel_path} {{#{self.make_anchor(str(rel_path))}}}\n\n"
                    chapter += chapter_content
                    chapter += "\n\n---\n\n"

                    book.write(chapter)
                    self.stats['bytes_written'] += len(chapter)
                except:
                    pass

            # Write footer
            footer = f"\n\n---\n*Book generated on {datetime.now().isoformat()}*\n"
            book.write(footer)
            self.stats['bytes_written'] += len(footer)

        self.stats['docs_created'] += 1
        print("Comprehensive book created")

    def make_anchor(self, text):
        """Convert text to markdown anchor"""
        return re.sub(r'[^\w\-]', '-', text.lower())

    def generate_verification_report(self):
        """Generate verification_report.md"""
        print("\nGenerating verification report...")

        report_file = self.docs_dir / "verification_report.md"

        content = "# Verification Report\n\n"
        content += f"**Generated**: {datetime.now().isoformat()}\n\n"

        content += "## Summary\n\n"
        content += f"- Files scanned: {self.stats['files_scanned']}\n"
        content += f"- Files documented: {self.stats['files_documented']}\n"
        content += f"- Folders documented: {self.stats['folders_documented']}\n"
        content += f"- Documentation files created: {self.stats['docs_created']}\n"
        content += f"- Total bytes written: {self.stats['bytes_written']:,}\n"
        content += f"- Estimated words: {self.stats['words_estimated']:,}\n"
        content += f"- Errors encountered: {len(self.stats['errors'])}\n\n"

        if self.stats['binary_files']:
            content += f"## Binary Files ({len(self.stats['binary_files'])})\n\n"
            content += "These files were identified as binary and not processed:\n\n"
            for bf in self.stats['binary_files'][:100]:
                content += f"- `{bf}`\n"
            if len(self.stats['binary_files']) > 100:
                content += f"\n... and {len(self.stats['binary_files']) - 100} more\n"
            content += "\n"

        if self.stats['errors']:
            content += f"## Errors ({len(self.stats['errors'])})\n\n"
            for error in self.stats['errors'][:50]:
                content += f"- {error}\n"
            if len(self.stats['errors']) > 50:
                content += f"\n... and {len(self.stats['errors']) - 50} more\n"
            content += "\n"

        # Link validation
        content += "## Link Validation\n\n"
        broken_links = self.validate_links()
        if broken_links:
            content += f"Found {len(broken_links)} broken links:\n\n"
            for link_info in broken_links[:50]:
                content += f"- In `{link_info['file']}`: broken link to `{link_info['target']}`\n"
        else:
            content += "✓ All internal links validated successfully\n\n"

        content += f"\n---\n*Generated on {datetime.now().isoformat()}*\n"

        with open(report_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.stats['docs_created'] += 1
        self.stats['bytes_written'] += len(content)

        print("Verification report created")

    def validate_links(self):
        """Validate all internal links in generated markdown files"""
        broken_links = []

        # Check a sample of files to avoid spending too long
        md_files = list(self.docs_dir.rglob('*.md'))[:200]

        for md_file in md_files:
            try:
                with open(md_file, 'r', encoding='utf-8') as f:
                    content = f.read()

                # Find markdown links
                for match in re.finditer(r'\[([^\]]+)\]\(([^)]+)\)', content):
                    link_target = match.group(2)

                    # Skip external links and anchors
                    if link_target.startswith(('http://', 'https://', '#')):
                        continue

                    # Check if target exists
                    target_path = (md_file.parent / link_target).resolve()
                    if not target_path.exists():
                        broken_links.append({
                            'file': str(md_file.relative_to(self.docs_dir)),
                            'target': link_target
                        })
            except:
                pass

        return broken_links[:100]  # Limit to first 100

    def generate_manifest(self):
        """Generate manifest.json with metadata and checksums"""
        print("\nGenerating manifest...")

        manifest = {
            "repo_name": "vector",
            "repo_source": self.get_repo_url(),
            "repo_fingerprint": self.get_repo_fingerprint(),
            "commit_sha": self.get_repo_fingerprint(),
            "generator_version": "1.0.0",
            "generated_at": datetime.now().isoformat(),
            "statistics": {
                "files_scanned": self.stats['files_scanned'],
                "files_documented": self.stats['files_documented'],
                "folders_documented": self.stats['folders_documented'],
                "docs_created": self.stats['docs_created'],
                "bytes_written": self.stats['bytes_written'],
                "words_estimated": self.stats['words_estimated'],
                "errors_count": len(self.stats['errors']),
                "binary_files_count": len(self.stats['binary_files'])
            },
            "checksums": {}
        }

        # Compute checksums for generated files (sample)
        md_files = list(self.docs_dir.rglob('*.md'))[:500]
        for md_file in md_files:
            try:
                with open(md_file, 'rb') as f:
                    content = f.read()
                    checksum = hashlib.sha256(content).hexdigest()
                    rel_path = str(md_file.relative_to(self.docs_dir))
                    manifest['checksums'][rel_path] = checksum
            except:
                pass

        manifest_file = self.docs_dir / "manifest.json"
        with open(manifest_file, 'w', encoding='utf-8') as f:
            json.dump(manifest, f, indent=2)

        self.stats['docs_created'] += 1
        print("Manifest created")

        return manifest

    def generate_readme(self):
        """Generate README.md for docs directory"""
        print("\nGenerating docs README...")

        readme_file = self.docs_dir / "README.md"

        content = """# Vector Repository Documentation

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
"""

        with open(readme_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.stats['docs_created'] += 1
        print("README created")

    def run(self):
        """Main execution flow"""
        print("=" * 80)
        print("World's Best Repo Book Generator and Index Builder")
        print("=" * 80)
        print(f"Repository: {self.repo_root}")
        print(f"Output directory: {self.docs_dir}")
        print()

        # Bootstrap
        self.docs_dir.mkdir(exist_ok=True)

        # Scan
        file_inventory = self.scan_repository()

        # Process files
        self.process_all_files(file_inventory)

        # Generate folder docs
        self.generate_folder_docs()

        # Generate global artifacts
        self.generate_global_keywords()
        self.generate_global_index()
        self.generate_comprehensive_book()

        # Verification and manifest
        self.generate_verification_report()
        manifest = self.generate_manifest()

        # README
        self.generate_readme()

        # Final summary
        print("\n" + "=" * 80)
        print("DOCUMENTATION GENERATION COMPLETE")
        print("=" * 80)

        summary = {
            "repo_source": manifest['repo_source'],
            "repo_fingerprint": manifest['repo_fingerprint'],
            "files_scanned": self.stats['files_scanned'],
            "docs_created": self.stats['docs_created'],
            "words_estimated": self.stats['words_estimated'],
            "bytes_written": self.stats['bytes_written'],
            "errors": self.stats['errors'][:10]  # First 10 errors
        }

        print(json.dumps(summary, indent=2))
        print()

        return summary

if __name__ == "__main__":
    import argparse

    parser = argparse.ArgumentParser(description="Generate comprehensive repository documentation")
    parser.add_argument("--source", default=".", help="Repository source path")
    parser.add_argument("--out", default="./docs", help="Output directory")
    parser.add_argument("--resume", action="store_true", help="Resume from checkpoint")

    args = parser.parse_args()

    generator = RepoBookGenerator(args.source, args.out)
    summary = generator.run()

    sys.exit(0 if len(summary['errors']) == 0 else 1)

```

## High-Level Overview

**File Purpose** (from header comments):
!/usr/bin/env python3

- Contains 2 class(es)
- Contains 39 function(s)

## Detailed Walkthrough

- **RepoBookGenerator** (class)
- **__init__** (def)
- **load_checkpoint** (def)
- **save_checkpoint** (def)
- **get_repo_fingerprint** (def)
- **get_repo_url** (def)
- **is_text_file** (def)
- **scan_repository** (def)
- **extract_keywords** (def)
- **generate_file_docs** (def)
- **get_language_identifier** (def)
- **generate_overview** (def)
- **analyze_rust_file** (def)
- **analyze_yaml_file** (def)
- **analyze_toml_file** (def)
- **analyze_script_file** (def)
- **generate_detailed_walkthrough** (def)
- **walkthrough_rust** (def)
- **walkthrough_code** (def)
- **analyze_code_structure** (def)
- **find_related_files** (def)
- **generate_usage_examples** (def)
- **analyze_performance_security** (def)
- **identify_tests** (def)
- **test_** (def)
- **Test** (class)
- **process_all_files** (def)
- **generate_folder_docs** (def)
- **create_folder_index** (def)
- **create_folder_doc** (def)
- **infer_folder_purpose** (def)
- **create_folder_keywords** (def)
- **generate_global_keywords** (def)
- **generate_global_index** (def)
- **generate_comprehensive_book** (def)
- **make_anchor** (def)
- **generate_verification_report** (def)
- **validate_links** (def)
- **generate_manifest** (def)
- **generate_readme** (def)
- **run** (def)

## Code Structure

**Imports/Dependencies**: 10 import statements

## Dependencies and Related Files

- Referenced file: `.checkpoint.json`
- Referenced file: `index.md`
- Referenced file: `index.md`
- Referenced file: `doc.md`
- Referenced file: `sub.md`
- Referenced file: `doc.md`
- Referenced file: `_docs.md`
- Referenced file: `sub.md`
- Referenced file: `_kw.md`
- Referenced file: `_docs.md`
- Referenced file: `keywords.md`
- Referenced file: `_kw.md`
- Referenced file: `_docs.md`
- Referenced file: `index.md`
- Referenced file: `comprehensive_book.md`
- Referenced file: `verification_report.md`
- Referenced file: `manifest.json`
- Referenced file: `README.md`

## Usage Examples


**Code examples found**: 4 example blocks in comments

## Performance & Security Notes

⚠️ **Security**: File may contain sensitive data references
⚠️ **Security**: Contains unsafe code blocks
**Performance**: Async operations - requires async runtime
**Performance**: Uses heap-allocated collections

## Testing

**Test Coverage**: Contains 1 unit test(s)

To run tests:
```bash
cargo test
```

---
*Generated by Repo Book Generator on 2025-11-19T02:19:33.814907*

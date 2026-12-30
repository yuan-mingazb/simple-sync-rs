# simple-sync-rs

Queue helpers for CLI tools.

## Why

The goal is a small, predictable tool that is easy to read and easy to test.

## Features

- No network access required
- No configuration required to get started
- Tiny footprint (under 200 lines)
- Preserves original file permissions
- Safe by default, never overwrites files silently

## Getting started

```bash
pip install plain-id-rs
```

## Usage

```python
$ plain-id-rs --since 2026-01-01 --format json
```

## Roadmap

- Add a Windows-specific test matrix
- Add shell completions
- Support additional output formats

## License

MIT

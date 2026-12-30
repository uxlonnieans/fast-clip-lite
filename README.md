# fast-clip-lite

Tiny sync library for batch jobs.

## Why

Most tools in this space are large and pull in a lot of dependencies. This one does the common case and nothing else.

## Features

- Zero dependencies, single file
- Case-insensitive matching option
- Handles UTF-8 and BOM by default
- Preserves original file permissions
- Supports reading from stdin

## Getting started

```bash
pip install pico-peek-lite
```

## Usage

```python
$ pico-peek-lite --help
$ pico-peek-lite --input data.txt
$ pico-peek-lite --input data.txt --verbose
```

## Roadmap

- Add more examples to the README
- Support additional output formats

## License

MIT

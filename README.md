# Project

## Quick Start

1. **Read CLAUDE.md first** - Contains essential rules for Claude Code
2. Follow the pre-task compliance checklist before starting any work
3. Use proper module structure under `src/main/python/`
4. Commit after every completed task

## Project Structure

```
Project/
├── src/main/python/    # Main Python source code
│   ├── core/           # Core business logic
│   ├── utils/          # Utility functions
│   ├── models/         # Data models
│   ├── services/       # Service layer
│   └── api/            # API endpoints
├── src/test/           # Test code
├── docs/               # Documentation
├── tools/              # Development tools
├── examples/           # Usage examples
└── output/             # Generated output files
```

## Development Guidelines

- **Always search first** before creating new files
- **Extend existing** functionality rather than duplicating
- **Use Task agents** for operations >30 seconds
- **Single source of truth** for all functionality
- **Commit frequently** with descriptive messages
- **Push to GitHub** after every commit for backup

## Getting Started

```bash
# Install dependencies (when you have them)
pip install -r requirements.txt

# Run tests
python -m pytest src/test/

# Run the application
python -m src.main.python.core.main
```

## License

[Add your license here]

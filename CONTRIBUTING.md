# Contributing to bharat-pii 🇮🇳

Thanks for taking the time to contribute!

## Ways to Contribute
- Add new PII detectors
- Improve regex accuracy
- Add tests
- Improve documentation
- Report bugs and edge cases

---

## Development Setup

Using uv:

    uv venv
    uv pip install -e .
    uv pip install pytest
    uv run pytest

---

## Adding a New Detector

1. Create a detector in `bharat_pii/detectors/`
2. Implement `BaseDetector`
3. Add the entity to `EntityType`
4. Register the detector
5. Add tests under `tests/`

---

## Coding Guidelines

- Python 3.10+
- Keep detectors deterministic
- Avoid breaking public APIs
- Add tests for new features

---

## Pull Requests

- One feature or fix per PR
- Clear commit messages
- Explain edge cases in the description

Thanks for helping improve bharat-pii!

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

This project uses `uv` as the package manager. Key commands:

- **Install dependencies**: `uv sync`
- **Run the application**: `uv run python main.py`
- **Add new dependencies**: `uv add <package-name>`
- **Remove dependencies**: `uv remove <package-name>`
- **Build package**: `uv build`

## Project Structure

This is a minimal FastAPI project setup with:

- **main.py**: Currently contains a simple "Hello World" function, but this is intended to be a FastAPI application based on the project dependencies
- **pyproject.toml**: Project configuration with FastAPI as the main dependency
- **uv.lock**: Lockfile managing exact dependency versions
- **Python version**: 3.13 (specified in .python-version)

## Architecture Notes

- Project uses modern Python packaging with pyproject.toml
- Currently has FastAPI as a dependency but the main.py doesn't implement any FastAPI functionality yet
- Uses uv for fast Python package management instead of pip/poetry
- No test framework is currently configured
- No linting or formatting tools are configured

## Development Setup

1. Ensure Python 3.13+ is installed
2. Install uv package manager if not already available
3. Run `uv sync` to install dependencies
4. The project is ready for FastAPI development
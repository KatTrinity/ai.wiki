#!/usr/bin/env python3
"""Short one-liner.

Longer description:
- What the script does
- Inputs/outputs
- Any side effects (files, DB, network)
"""
"""
The golden order
Shebang + encoding (optional for scripts)
Module docstring (what/why)
Imports (stdlib → third-party → local; one block each)
Constants / env / config defaults
Logger setup (library-safe)
Dataclasses / Typed aliases / Custom exceptions
Pure helpers (small pure functions)
Core classes & functions (the main logic)
Public API (__all__, thin wrappers)
CLI: argparse + main() that returns an exit code
if __name__ == "__main__": raise SystemExit(main())"""

from __future__ import annotations

# 1) Imports — stdlib, third-party, local (in that order)
import os
import sys
import json
import logging, argparse
from pathlib import Path
from dataclasses import dataclass
from typing import Iterable, Optional, Tuple

# Third-party
# import requests

# Local imports
# from mypkg.utils import slugify

# 2) Constants / Env defaults (keep configurable but safe)
APP_NAME = "my_tool"
DEFAULT_DB = Path("database") / "app.sqlite"
LOG_LEVEL = os.getenv("LOG_LEVEL", "INFO").upper()

# 3) Logger (library-safe: don’t call basicConfig if this might be imported)
logger = logging.getLogger(__name__)
if not logger.handlers:
    _h = logging.StreamHandler()
    _f = logging.Formatter("%(asctime)s [%(levelname)s] %(name)s: %(message)s",
                           "%H:%M:%S")
    _h.setFormatter(_f)
    logger.addHandler(_h)
logger.setLevel(LOG_LEVEL)

# 4) Data & Errors
@dataclass(slots=True)
class JobSpec:
    input_path: Path
    output_path: Path
    force: bool = False

class UserInputError(Exception):
    """Bad CLI or config given by the user."""

# 5) Small helpers (pure if possible)
def ensure_parent(p: Path) -> None:
    p.parent.mkdir(parents=True, exist_ok=True)

def read_text(p: Path) -> str:
    return p.read_text(encoding="utf-8", errors="ignore")

# 6) Core logic (reference-quality functions/classes)
def transform(text: str) -> str:
    """Your core work. Deterministic and testable."""
    return text.strip() + "\n"

def run_job(spec: JobSpec) -> Path:
    logger.info("Running job: %s", spec)
    if not spec.input_path.exists():
        raise UserInputError(f"Input not found: {spec.input_path}")
    ensure_parent(spec.output_path)
    out = transform(read_text(spec.input_path))
    spec.output_path.write_text(out, encoding="utf-8")
    logger.info("Wrote %s (%d bytes)", spec.output_path, len(out.encode()))
    return spec.output_path

# 7) Public API (thin wrappers you can import elsewhere)
def process_file(input_path: str | Path, output_path: str | Path, *, force=False) -> Path:
    return run_job(JobSpec(Path(input_path), Path(output_path), force))

__all__ = ["JobSpec", "process_file", "UserInputError"]

# 8) CLI glue
def _build_parser() -> "argparse.ArgumentParser":
    import argparse
    ap = argparse.ArgumentParser(
        prog=APP_NAME,
        description="Do the thing from A to B."
    )
    ap.add_argument("--in",  dest="inp", required=True, help="Input file")
    ap.add_argument("--out", dest="out", required=True, help="Output file")
    ap.add_argument("--force", action="store_true", help="Overwrite outputs")
    ap.add_argument("--log-level", default=LOG_LEVEL,
                    help="DEBUG, INFO, WARNING, ERROR")
    return ap

def main(argv: Optional[list[str]] = None) -> int:
    import argparse
    ap = _build_parser()
    args = ap.parse_args(argv)

    # Update log level at runtime
    logger.setLevel(args.log_level.upper())

    try:
        process_file(args.inp, args.out, force=args.force)
        return 0
    except UserInputError as e:
        logger.error(str(e))
        return 2
    except Exception:
        logger.exception("Unhandled error")
        return 1

if __name__ == "__main__":
    raise SystemExit(main())


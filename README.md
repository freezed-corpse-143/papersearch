# OpenReview and arXiv Paper Search Tool

## Overview

This Python script searches for academic papers containing specific keywords in their titles across two platforms:
- **OpenReview**: A platform for open peer review and academic publishing
- **arXiv**: A preprint repository for scientific papers

The tool performs parallel searches on both platforms and returns unique paper titles that match the search criteria.

## Features

- **Dual-platform search**: Simultaneously queries OpenReview and arXiv databases
- **Keyword filtering**: Matches papers containing all specified keywords in their titles (case-insensitive)
- **Duplicate handling**: Uses sets to ensure unique results
- **Error handling**: Gracefully handles API limitations and empty result pages

## Requirements

- Python 3.x
- `openreview` Python package
- `arxiv` Python package

## Installation

1. Install required packages:
```bash
pip install openreview-py arxiv
```

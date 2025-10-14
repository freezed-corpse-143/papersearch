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
- **Review and Rebuttal Extraction**: Extracts detailed review comments and author rebuttals from OpenReview submissions

## Requirements

- Python 3.x
- `openreview` Python package
- `arxiv` Python package

## Installation

1. Install required packages:
```bash
pip install openreview-py arxiv
```

## Usage Examples

### Basic Search
```python
# Search for papers with specific keywords
keywords = ["machine learning", "neural networks"]
results = search_papers(keywords)
```

### OpenReview Data Extraction
```python
# Extract reviews and rebuttals from OpenReview submissions
venue_id = "ICLR.cc/2024/Conference"
submissions = client_v2.get_all_notes(
    invitation=f'{venue_id}/-/{submission_name}',
    details='replies'
)

for submission in submissions:
    reviews, rebuttals = extract_reviews_and_rebuttals_ICLR(submission)
    print(f"Found {len(reviews)} reviews and {len(rebuttals)} rebuttals")
```

## Data Structure

### Review Object
```python
{
    'id': 'review_id',
    'reviewer': 'reviewer_signature',
    'rating': 'numeric_rating',
    'summary': 'review_summary',
    'strengths': 'paper_strengths',
    'weaknesses': 'paper_weaknesses',
    'questions': 'reviewer_questions',
    'confidence': 'reviewer_confidence'
}
```

### Rebuttal Object
```python
{
    'id': 'rebuttal_id',
    'title': 'rebuttal_title',
    'comment': 'author_response',
    'authors': 'author_signature'
}
```

## Configuration

### OpenReview Parameters
```python
venue_id = "ICLR.cc/2024/Conference"  # Conference venue ID
submission_name = "Submission"        # Submission type
reply_type = "Rebuttal"              # Reply type to extract
```

## Error Handling

- Handles API rate limiting and timeouts
- Gracefully manages missing or incomplete data fields
- Provides fallback values for optional fields

## Contributing

Please ensure all new features include proper error handling and maintain backward compatibility with existing data structures.
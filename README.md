# Markdown to Google Docs Converter

Convert markdown meeting notes to formatted Google Docs with proper styling, checkboxes, and @mentions.

## Quick Start

1. Open in [Google Colab](https://colab.research.google.com/)
2. Upload `markdown_to_google_doc.ipynb`
3. Run all cells (Runtime → Run all)
4. Authenticate with your Google account
5. Get the link to your formatted Google Doc

## Requirements

```
google-api-python-client
google-auth-httplib2
google-auth-oauthlib
```

## Supported Markdown

| Syntax           | Output              |
| ---------------- | ------------------- |
| `# Title`        | Heading 1           |
| `## Section`     | Heading 2           |
| `### Subsection` | Heading 3           |
| `- Item`         | Bullet point        |
| `  - Nested`     | Indented bullet     |
| `- [ ] Task`     | Unchecked checkbox  |
| `- [x] Done`     | Checked checkbox    |
| `@name`          | Bold, blue mention  |
| `---` + text     | Gray, italic footer |

## Troubleshooting

**Authentication fails**: Ensure pop-ups aren't blocked, clear browser cache

**Formatting issues**: Check markdown syntax - space after `#`, `-`, and inside `[ ]`

**Module not found**: Run the installation cell first and wait for completion

**API errors**: Re-authenticate or check internet connection

## Files

- `markdown_to_google_doc.ipynb` - Main notebook
- `sample_meeting_notes.md` - Example input
- `requirements.txt` - Dependencies

## Notes

- Each run creates a new Google Doc
- Documents are saved to your Google Drive
- Works best with standard markdown features

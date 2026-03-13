---
description: Export transcriptions and notes from HiDock recordings
argument-hint: <recording-id> [format]
---

# Export HiNotes Transcriptions

Export transcriptions and notes from a specific HiDock recording.

1. Accept the recording ID or name from the arguments
2. Use the HiNotes MCP tools to retrieve the recording data from the device
3. If a format is specified (txt, csv, md), export in that format; default to markdown
4. Present the exported content including:
   - Recording metadata (date, duration, speakers)
   - Full transcription text
   - AI-generated summary if available
   - Any user-marked highlights
5. If no recording ID is provided, list available recordings and ask the user to select one

The user invoked this command with: $ARGUMENTS

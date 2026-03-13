---
name: hinotes-best-practices
description: Best practices for working with HiNotes and HiDock recordings. Use when managing voice recordings, transcriptions, meeting notes, audio exports, or integrating HiDock device data into development workflows.
---

# HiNotes Best Practices

## Overview

HiNotes is an AI-powered voice transcription and summary tool from HiDock. It transforms audio recordings from HiDock devices (H1, H1E, P1, P1 Mini) into clear, organized meeting transcripts and summaries.

## Key Capabilities

- **Voice Transcription**: Long-form recording with fast AI-powered transcription
- **Speaker Identification**: Automatic speaker labels in transcripts (Pro feature)
- **AI Summaries**: Highlighted summaries and key takeaways from meetings
- **Real-time Marks**: User-placed markers during recording for quick navigation
- **Export Formats**: TXT, CSV, PDF, and integration with Notion and Google Docs

## Working with the HiDock MCP Server

The HiNotes plugin uses the `hidock-mcp` server to communicate with HiDock devices over USB. The server provides tools for:

- Connecting to and querying device information
- Listing and managing recordings stored on the device
- Retrieving firmware and serial number details
- Managing device storage

### Prerequisites

- A HiDock device (H1, H1E, P1, or P1 Mini) connected via USB
- Node.js 22 or later
- The `libusb` system library (required by the USB transport layer)

### Tips

- Always check device connectivity before attempting file operations
- Use the device info command to verify firmware version compatibility
- Large recordings may take time to transfer over USB; be patient with file operations
- Recordings are stored on the device's internal storage; check available space before long sessions

## Integration Patterns

### Meeting Notes in Code Reviews
When working on code reviews, reference relevant meeting transcripts to provide context for design decisions discussed in meetings.

### Exporting to Documentation
Export transcriptions to markdown format for easy inclusion in project documentation, ADRs (Architecture Decision Records), or wiki pages.

### Speaker-Tagged Action Items
Use speaker identification in transcripts to extract and assign action items from meeting notes directly into issue trackers.

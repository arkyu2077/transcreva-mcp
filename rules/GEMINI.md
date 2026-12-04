# Transcreva — Gemini CLI Context

Use the connected `transcreva` remote MCP server (`https://transcreva.net/api/mcp`) when the user wants to transcribe audio or video files (MP3, M4A, WAV, OGG, OPUS, AAC, FLAC, MP4, MOV, WEBM) into timestamped text, SRT/VTT subtitles, JSON, or Word (DOCX) in Brazilian Portuguese (`pt`) or 12+ other languages.

## Recommended Workflow

1. **Check account quota**: Call `get_account_quota` (read-only) to inspect plan limits and remaining hours.
2. **Local files**: Call `prepare_media_upload` with `filename` and exact `size_bytes`, upload the file bytes via HTTP `PUT` to the returned `uploadUrl`, and pass the returned `upload_token` to `transcribe_media`.
3. **Public URLs**: Call `transcribe_media` directly with `source`, optional `language` (default `"pt"`), `diarize` (speaker identification), and `format` (`txt` | `srt` | `vtt` | `json` | `docx`).
4. **Retrieve or search transcripts**: Use `get_transcription` (with optional `format`) and `list_transcriptions` (read-only).
5. **Edit or delete**: Confirm with the user before calling `rename_speakers` or `delete_transcription` (destructive action).

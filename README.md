# social_tools - Social Media Video MCP Server

A minimal MCP (Model Context Protocol) server that transcribes and analyzes social media video links using `yt-dlp` → `ffmpeg` → `OpenAI Whisper`.

**Note:** This tool works with all LLMs because it only outputs text (no visual analysis). The prompts are designed to ask the LLM to acknowledge if the audio makes any references the visuals.

## Features

- **Transcribe videos** from social media platforms (Instagram, etc.) using `yt-dlp` → `ffmpeg` → `OpenAI Whisper`
- **Analyze** video content for engagement strategies
- **Summarize** video content concisely
- **Teach** from educational video content

## Prerequisites

- [Conda](https://docs.conda.io/en/latest/)
- [FFmpeg](https://ffmpeg.org/download.html) (install via conda or your package manager)
- [jq](https://jqlang.org/download/) (usually pre-installed on macOS)

## Installation

```bash
# Create project directory
mkdir video_mcp && cd video_mcp

# Create cache directory
mkdir .cache

# Create conda environment
conda create -n video_mcp python=3.11
conda activate video_mcp

# Install dependencies
python3 -m pip install -U openai-whisper
python3 -m pip install -U pip hatchling wheel
python3 -m pip install --force-reinstall "yt-dlp[default] @ https://github.com/yt-dlp/yt-dlp/archive/master.tar.gz"
python3 -m pip install "yt-dlp[default,curl-cffi]"

# Deactivate when done
conda deactivate
```

## Usage

## Adding to Your AI Assistant

If you're using an MCP-compatible AI assistant (like Cursor, VS Code with MCP support, or other MCP-enabled tools), you'll need to configure the server there as well.

**For Opencode:** See the "To Configure in Opencode" section below.

**For Other MCP Clients:** I wish you the best of luck.

### To Configure in Opencode

Add to your `opencode.jsonc` (`~/.config/opencode/opencode.jsonc` on macOS):

```jsonc
{
  "mcp": {
    "social_tools": {
      "type": "local",
      "enabled": true,
      "command": ["/path/to/video_mcp.sh"],
      "cwd": "/path/to/video_mcp/",
      "timeout": 600000
    }
  }
}
```

**Note:** Set a higher timeout (e.g., 1800000 = 30 minutes) for long videos. If the request times out, you may need to reinstall yt-dlp as platform updates can break older versions or increase the timeout.

## Available Tools

### `transcribe_video`
Downloads a video, extracts audio, and transcribes it using Whisper.

**Arguments:**
- `link` (string, required): The URL of the video to transcribe

**Returns:**
- Transcribed audio text from the video

## Available Prompts

Prompts can be invoked via `/prompt` in most MCP-compatible software (e.g., `/analyze`, `/summarize`, `/teach`, `/transcribe`).

**Note:** Prompts are optional. The LLM can use natural language to request transcription, and it will understand to use the `transcribe_video` tool automatically. Although the promtps may yield better result as they are prewritten.

### `analyze`
Analyzes video content to provide insights on engagement strategies and structure.

**Arguments:**
- `links` (string, required): Space-separated list of video links to analyze

### `summarize`
Provides a concise overview of video content.

**Arguments:**
- `links` (string, required): Space-separated list of video links to summarize

### `teach`
Extracts educational content and structures it for easy learning.

**Arguments:**
- `links` (string, required): Space-separated list of educational video links

### `transcribe`
Generates plain text transcripts of video content.

**Arguments:**
- `links` (string, required): Space-separated list of video links to transcribe

## Uninstallation

```bash
conda activate video_mcp
pip uninstall openai-whisper
conda deactivate

rm -rf video_mcp
conda remove video_mcp --all

# Remove MCP configuration from opencode.jsonc
```

## Notes

- The `.cache/` directory is required and used for temporary files
- yt-dlp downloads to `.cache/`, Whisper outputs to `.cache/audio.txt`
- The script automatically cleans up `.cache/*.mp3` and `.cache/*.txt` after processing
- Invalid links return `{"text":"Invalid link: '...'"}
- The `turbo` Whisper model is used for faster processing

## References

- Based on: https://dev.to/antonum/minimalistic-mcp-server-in-bash-script-10k5
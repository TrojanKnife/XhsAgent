# XhsAgent - Xiaohongshu OpenClaw Skill

Login and post to Xiaohongshu (RED) using OpenClaw browser automation.

## Features

- ✅ QR code login (AI sends QR code, you scan)
- ✅ Auto-save login session
- ✅ Post images and text
- ✅ No configuration needed (uses default browser profile)

## Quick Start

1. Make sure OpenClaw is installed
2. Ask AI to use this skill
3. AI will open browser and show login QR code
4. Scan QR code with Xiaohongshu app
5. Tell AI "done" or "scanned"
6. AI verifies login and saves session

Now you can ask AI to post for you!

## Login Flow

```
AI opens Xiaohongshu → AI shows QR code → You scan → Tell AI "done" → AI verifies and saves
```

## Usage Examples

Ask AI to:

- "Login to Xiaohongshu"
- "Post a note with title xxx and content xxx"
- "Upload images and publish"

## Technical Details

- Uses OpenClaw built-in browser tool
- No config file changes required
- Uses "openclaw" browser profile by default
- Session cookies auto-persist

## More Info

See [SKILL.md](./SKILL.md)

# Xiaohongshu Browser Profile

This file contains instructions for Xiaohongshu automation using OpenClaw's browser tool.

## No Configuration Required

OpenClaw uses a default browser profile automatically. No configuration changes needed.

## Usage

The agent will use the default "openclaw" browser profile to:
1. Login to xiaohongshu.com (QR code)
2. Maintain session cookies
3. Create and publish posts
4. Check post status

## Login Process

1. Agent navigates to xiaohongshu.com
2. Agent clicks login and selects QR code login
3. Agent takes snapshot and shows you the QR code
4. You scan the QR code with your Xiaohongshu app
5. You tell agent "done" or "scanned"
6. Agent verifies login and saves cookies

## Tips

- The profile maintains login state across sessions
- If login expires, the agent will guide you through re-login
- Use QR code login for most reliable web authentication

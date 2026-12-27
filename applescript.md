---
title: "AppleScript utilities for Chrome"
description: "Small macOS AppleScript helpers for reading the URL of the current or all open Chrome tabs."
---

These are small, personal macOS command-line utilities, written as AppleScript scripts invoked via `osascript`. They live in `~/bin/` and depend on Google Chrome being installed and running. Both are read-only: they only query Chrome's open windows and tabs, they never modify browser state.

## Goal: when the user wants the URL of the current browser page

Run `~/bin/url`. It returns the URL of the active tab in the frontmost Chrome window, printed to stdout as a single line, with no trailing explanation or formatting.

```applescript
#! /usr/bin/env osascript

-- Copy the URL from the frontmost Chrome window.
-- The result is printed to stdout.
-- Pipe it to the 'pbcopy' command to get it on the clipboard.

tell application "Google Chrome"
	get URL of active tab of window 1
	end tell
```

Typical invocation:

```bash
~/bin/url
~/bin/url | pbcopy   # copy the current page's URL to the clipboard
```

Preconditions: Google Chrome must be running with at least one window open. The script always reads window 1 (the frontmost window) and its currently active tab — it has no way to target a specific tab or a background window.

## Goal: when the user wants a list of every open tab's URL in the current window

Run `~/bin/urls` (plural). It returns the URL of every tab in the frontmost Chrome window, one per line, in the order the tabs appear.

```applescript
#! /usr/bin/env osascript

-- Print the URLs of all tabs in the frontmost Chrome window.
tell application "Google Chrome"
  set output to ""
  repeat with t in (get tabs of window 1)
    tell t to set url to get URL
    tell t to set output to output & url & "\n"
  end repeat
  tell application "Terminal" to activate
-- Remove trailing \n from string to avoid extra blank line after the script output.
  set output to text 1 thru -2 of output
  output
end tell
```

Typical invocation:

```bash
~/bin/urls
```

Preconditions: same as `~/bin/url` — Chrome must be running with a window open. This script also activates the Terminal app as a side effect of printing its result, so expect focus to shift to Terminal when it runs. It only covers tabs in window 1; tabs in other Chrome windows aren't included.

## Summary of capabilities

| Intent | Script | Scope | Output |
| :-- | :-- | :-- | :-- |
| Get the URL of the page I'm currently looking at | `~/bin/url` | Active tab, frontmost window | One URL, one line |
| Get the URLs of everything I have open right now | `~/bin/urls` | All tabs, frontmost window only | One URL per line |

Both scripts are macOS-only (they shell out to `osascript` and address Chrome via Apple Events) and require Chrome, specifically, to be the browser in use — they won't work against Safari, Firefox, or other browsers, and there's no cross-platform equivalent.

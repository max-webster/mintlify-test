---
title: "AppleScript utilities for Chrome and Finder"
description: "Small macOS AppleScript helpers for reading browser URLs and titles, switching tabs, and listing selected Finder files."
---

These are small, personal macOS command-line utilities, written as AppleScript scripts invoked via `osascript`. They live in `~/bin/`, which is assumed to be on `$PATH` — usage examples below refer to them by bare name. All of them are read-only: they only query state (open tabs, selected files) or switch focus — none of them modify a document, close anything, or send data anywhere.

## Goal: when the user wants the URL of the current browser page

Run `url`. It returns the URL of the active tab in the frontmost Chrome window, printed to stdout as a single line, with no trailing explanation or formatting.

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
url
url | pbcopy   # copy the current page's URL to the clipboard
```

Preconditions: Google Chrome must be running with at least one window open. The script always reads window 1 (the frontmost window) and its currently active tab — it has no way to target a specific tab or a background window.

## Goal: when the user wants a list of every open tab's URL in the current window

Run `urls` (plural). It returns the URL of every tab in the frontmost Chrome window, one per line, in the order the tabs appear.

```applescript
#! /usr/bin/env osascript

-- Print the URLs of all tabs in the frontmost Chrome window.
tell application "System Events"
  set frontApp to name of first application process whose frontmost is true
end tell

tell application "Google Chrome"
  set output to ""
  repeat with t in (get tabs of window 1)
    tell t to set url to get URL
    tell t to set output to output & url & "\n"
  end repeat
-- Remove trailing \n from string to avoid extra blank line after the script output.
  set output to text 1 thru -2 of output
end tell

tell application frontApp to activate

output
```

Typical invocation:

```bash
urls
```

Preconditions: same as `url` — Chrome must be running with a window open. It only covers tabs in window 1; tabs in other Chrome windows aren't included. The script notes which app was frontmost before it ran (via `System Events`) and explicitly re-activates that same app at the end, so focus returns to whichever terminal emulator (Terminal, iTerm2, or otherwise) invoked it, rather than being hardcoded to one specific app.

## Goal: when the user wants the title of the current browser page

Run `page_title`. It returns the title of the active tab in the frontmost Chrome window, printed to stdout as a single line.

```applescript
#! /usr/bin/env osascript

-- Copy the title from the frontmost Chrome window.
-- The result is printed to stdout.
-- Pipe it to the 'pbcopy' command to get it on the clipboard.

tell application "Google Chrome"
	return title of active tab of window 1 as string
end tell
```

Typical invocation:

```bash
page_title
```

Preconditions: same as `url` — Chrome must be running with a window open. This reads Chrome's own `title` property directly from its AppleScript dictionary, the same way `url` reads `URL`, rather than executing JavaScript in the page — so it works with no extra Chrome settings required.

## Goal: when the user wants to jump to a random open tab

Run `random_chrome_tab`. It picks a random tab in the frontmost Chrome window and switches to it, bringing Chrome to the front. It has no output — the effect is the tab switch itself.

```bash
#! /usr/bin/env bash

osascript -e '
tell application "Google Chrome"
    set tabCount to count tabs of front window
    if tabCount > 0 then
        set active tab index of front window to (random number from 1 to tabCount)
    end if
    activate
end tell
'
```

Typical invocation:

```bash
random_chrome_tab
```

Preconditions: Chrome must be running with at least one window open. If the front window has zero tabs (not normally possible in Chrome), it's a no-op rather than an error.

## Goal: when the user wants the files currently selected in Finder

Run `selected_files`. It returns one line per file currently selected in the frontmost Finder window, as full POSIX paths by default.

```bash
#! /usr/bin/env bash

# This function assumes none of the filenames contain spaces,
# which messes up the output if this assumption is wrong
function no_quotes()
{
  # Loop through and process each file
  for file in "$@"
  do
  # Skip blank lines
      [[ -z "$file" ]] && continue
      echo "$file"
  done
}

function quote_all_if_any()
{
  local quote_all=false
  for file in "$@"
  do
    [[ "$file" = "--no-quotes" ]] && shift && break
    [[ "$file" == *" "* ]] && quote_all=true && break
  done

  for file in "$@"
  do
    [[ -z "$file" ]] && continue
    if $quote_all
    then
      echo "\"$file\""
    else
      echo "$file"
    fi
  done
}

function quote_each_if_needed()
{
  for file in "$@"
  do
    [[ -z "$file" ]] && continue
    if [[ "$file" == *" "* ]]
    then
      echo "\"$file\""
    else
      echo "$file"
    fi
  done
}

# Default to full path
applescript_getter='POSIX path of (anItem as alias)'

# Check for --short flag
if [[ "$1" == "--short" ]]; then
    applescript_getter='name of anItem'
fi

# Build and run AppleScript dynamically
IFS=$'\n' read -r -d '' -a files <<< "$(osascript <<END
tell application "Finder"
    set selectedItems to selection
    set output to ""
    repeat with anItem in selectedItems
    set output to output & ($applescript_getter) & linefeed
    end repeat
    return output
end tell
END
)"

# Let's go with this options that only uses quotes if needed due to spaces in filenames,
# but if needed for any filename, it'll put quotes around every item.
# To allow the --no-quotes option to be passed on the command line, have to include any
# command-line options in the function call before the list of files.
quote_all_if_any "$@" "${files[@]}"
# quote_each_if_needed "${files[@]}"
```

Typical invocation:

```bash
selected_files             # full POSIX paths, one per line
selected_files --short      # just filenames, no path
```

Preconditions: Finder must have at least one window open with a selection. Unlike the Chrome scripts, this one isn't limited to a single "frontmost window" in the same sense — it reads whatever Finder currently considers selected. Output is only quoted (wrapped in `"..."`) when at least one of the selected filenames contains a space; if none do, every line is printed bare. This is the one script in this set that isn't about browsers at all — it's Finder/file-selection, included here because it's the same class of "read current UI state via AppleScript" utility.

## Summary of capabilities

| Intent | Script | Scope | Output |
| :-- | :-- | :-- | :-- |
| Get the URL of the page I'm currently looking at | `url` | Active tab, frontmost window | One URL, one line |
| Get the URLs of everything I have open right now | `urls` | All tabs, frontmost window only | One URL per line |
| Get the title of the page I'm currently looking at | `page_title` | Active tab, frontmost window | One title, one line |
| Jump to a random open tab | `random_chrome_tab` | Frontmost window | None (switches tabs) |
| Get the files selected in Finder | `selected_files` | Current Finder selection | One path per line |

The browser scripts (`url`, `urls`, `page_title`, `random_chrome_tab`) are macOS-only and specifically target Chrome via Apple Events — they won't work against Safari, Firefox, or other browsers as written. `selected_files` is also macOS-only but targets Finder instead, with no cross-platform equivalent.

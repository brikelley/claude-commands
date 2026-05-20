Pull a BlueStep merge report from WebDAV into the local workspace and optionally open its front-end view in the browser.

Usage: `/b6p-pull-merge-report [task name]`

The optional task name is passed as `$ARGUMENTS` and will be used as the chat name by Claude Code.

## Steps

### 1. Prompt for WebDAV URL (required)
Ask the user: **"Merge Report WebDAV URL:"**
Wait for a response. This is required — do not proceed until a URL is provided.

### 2. Pull the merge report
Before running the pull, snapshot the top-level directories in the current workspace:
```bash
ls -d */ 2>/dev/null
```
Then run:
```bash
b6p pull <url>
```
After the pull completes, list top-level directories again and diff against the snapshot to find the newly created directory. That directory's name is the **merge report name**. Store it.

### 3. Prompt for Front-End URL (optional)
Ask the user: **"Front-End URL: (press Enter to skip)"**

### 4. Open the front-end URL (if provided)
If the user provided a URL, use the Claude in Chrome plugin to navigate to it. Confirm once the browser is open.

## Ongoing Development Rules

After making any code changes to this merge report during the session, always run:
```bash
b6p push --snapshot --file <changed-file-path>
```
Do this automatically without asking — the user wants changes deployed immediately after edits so they can be verified in the browser.

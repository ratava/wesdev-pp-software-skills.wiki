# Install in Grok (Grok Build)

**Before you start:** the skill runs in **Grok Build**, xAI's agent CLI, not in the Grok chat app. Grok Build needs an xAI sign-in on a Grok plan, or an xAI API key, and plans and limits change often, so check [x.ai/build](https://x.ai/build) for the current requirements. You also need **Node.js** for the `npx` install command. See [Requirements and Recommendations](Requirements-and-Recommendations).

Grok uses the same platform-neutral build as ChatGPT. You install it with the open-source [skills CLI](https://github.com/vercel-labs/skills), pointed at the skill's own folder.

1. Install Grok Build if you don't have it. In Windows PowerShell:

   ```
   irm https://x.ai/cli/install.ps1 | iex
   ```

   On macOS or Linux:

   ```
   curl -fsSL https://x.ai/cli/install.sh | bash
   ```

   Check it worked with `grok --version`. The first time you run `grok` it opens a browser so you can sign in.

2. Install VideoExpress Scripting for all your projects:

   ```
   npx skills add https://github.com/ratava/videoexpress-scripting-skill/tree/main/chatgpt/skills/videoexpress-scripting -a grok -g
   ```

   `-g` installs to `~/.grok/skills/`. Leave it off to install into the current folder's `.grok/skills/` only.

   **Use the full folder URL above.** `npx skills add ratava/videoexpress-scripting-skill` on its own installs the Claude build, which is worded for Claude.

3. Optional: install the sister skill, **VideoExpress Prompt**, a step-by-step wizard for one image or clip prompt:

   ```
   npx skills add https://github.com/ratava/videoexpress-scripting-skill/tree/main/chatgpt-prompt/skills/videoexpress-prompt -a grok -g
   ```

4. Start Grok Build with `grok` and try *"I've got an idea for a VideoExpress video. Help me plan it."*

## Updating

Run the same `npx skills add` command again to replace the installed copy with the latest version.

## Letting Grok drive VideoExpress

Grok Build controls a browser through a plugin (for example Chrome DevTools), not the core CLI. Install one if you want the automated or shared [operating modes](Home#6-generate-choose-an-operating-mode); without it you paste the prompts into VideoExpress yourself. Grok still stops at every checkpoint for you to pick images and takes.

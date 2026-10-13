# Install VideoExpress Prompt

**VideoExpress Prompt** is the companion skill to VideoExpress Scripting: a step-by-step wizard that writes **one** paste-ready prompt, a start image, a clip, or an image and its clip, or improves a prompt you already have. It uses the same prompt rules, styles and lip-sync methods as VideoExpress Scripting. Use it for a single shot; use VideoExpress Scripting for a whole multi-clip video. The two can be installed side by side.

It installs from the same place as VideoExpress Scripting. Pick your platform:

- [Claude Desktop](#claude-desktop)
- [ChatGPT](#chatgpt)
- [Grok (Grok Build)](#grok-grok-build)

See [Requirements and Recommendations](Requirements-and-Recommendations) for what each platform needs.

## Claude Desktop

Plugins need a paid Claude plan (Pro, Max, Team or Enterprise).

1. Open Claude Desktop and click **Plugins** in the left sidebar under Customize.
2. If you already installed VideoExpress Scripting, the **VideoExpress Scripting** marketplace is in your list: skip to step 5.
3. Otherwise choose **+ Add**, then **Add Marketplace**.
4. Enter the source and click **Sync**:

   ```
   ratava/videoexpress-scripting-skill
   ```

5. Open the **VideoExpress Scripting** marketplace and click **Install** on **VideoExpress Prompt**.
6. Start a chat and try: *"Help me write one VideoExpress clip prompt."*

Updates arrive automatically while **Sync automatically** is left on. Step-by-step screenshots of the marketplace steps are on [Install in Claude Desktop](Install-Claude-Desktop).

## ChatGPT

1. In ChatGPT, open **Settings → Plugins**.
2. If you already installed VideoExpress Scripting, the marketplace is already added: skip to step 4.
3. Otherwise click **Add → Add a Marketplace** and enter **ratava/videoexpress-scripting-skill** as the source.
4. Open the **Personal** tab and click **+** next to **VideoExpress Prompt**.
5. Start a chat and try: *"Help me write one VideoExpress clip prompt."*

Screenshots of the marketplace steps are on [Install in ChatGPT](Install-ChatGPT).

## Grok (Grok Build)

The skill runs in **Grok Build**, xAI's agent CLI, not the Grok chat app. You need Node.js, and Grok Build set up as on [Install in Grok](Install-Grok).

1. Install VideoExpress Prompt for all your projects:

   ```
   npx skills add https://github.com/ratava/videoexpress-scripting-skill/tree/main/chatgpt-prompt/skills/videoexpress-prompt -a grok -g
   ```

   Use the full folder URL: the repo name on its own installs a different build.

2. Start Grok Build with `grok` and try: *"Help me write one VideoExpress clip prompt."*

To update, run the same command again.

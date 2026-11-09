# Install in DeepSeek

**Before you start:** this is for DeepSeek's agent tools, [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (the desktop app, its Web UI and the `dsh` command) and the Deep Code terminal assistant. The DeepSeek Chat website and app don't support skills. DeepSeek Harness is a developer preview and changes quickly; see [Requirements and Recommendations](Requirements-and-Recommendations).

DeepSeek uses the same build of the skills as ChatGPT, Grok and Gemini. There are two ways in:

- [As a plugin](#as-a-plugin-desktop-app) in the DeepSeek Harness desktop app: installs **VideoExpress Scripting** and the companion skill **VideoExpress Prompt** together, straight from GitHub.
- [As a skill folder](#as-a-skill-folder) for DeepSeek Harness or Deep Code: you copy the folder in yourself.

## As a plugin (desktop app)

1. Open DeepSeek Harness and click **Plugins** in the sidebar.

2. Click the arrow next to **Add plugin**, then **Install a third-party plugin**.

<!-- screenshot: 1 DeepSeek_Plugins_Add.png -->

3. Enter `github:ratava/videoexpress-scripting-skill` and click **Install**. Leave **Registry** as it is.

<!-- screenshot: 2 DeepSeek_Add_Plugin_Dialog.png -->

4. When it says **Installed**, click **Enable now**.

<!-- screenshot: 3 DeepSeek_Installed.png -->

5. On the plugin's page, check that the toggle at the top right is **on**, and turn it on if it isn't. The component below it should show **Running**.

<!-- screenshot: 4 DeepSeek_Plugin_Running.png -->

6. Start a new session and try *"I've got an idea for a VideoExpress video. Help me plan it."* DeepSeek picks the skill up when it's relevant; to call it by name, type `/` and choose **videoexpress-scripting** (or **videoexpress-prompt** for a single shot).

### From the command line

You can install the same plugin with the `dsh` command. In the desktop app, choose **Manage dsh Command… → Install** once, then **quit the app fully** (including from the system tray) and run in a new terminal:

```
dsh plugin --profile desktop add github:ratava/videoexpress-scripting-skill
```

<!-- screenshot: 5 DeepSeek_CLI_Install.png -->

Open the app again and turn the plugin on under **Plugins** (step 5 above). If you use the Web UI (`npx @deepseek-ai/dsh web`) instead of the desktop app, use `--profile web`.

### Updating

DeepSeek Harness doesn't update third-party plugins by itself. To get a new release, open the plugin's page, click **Uninstall**, and install it again (steps 2 to 5).

## As a skill folder

This works in the DeepSeek Harness desktop app, the `dsh` command and Deep Code.

1. Download the zips from the [latest release](https://github.com/ratava/videoexpress-scripting-skill/releases/latest):
   - `videoexpress-scripting-chatgpt.zip` for **VideoExpress Scripting**
   - `videoexpress-prompt-chatgpt.zip` for the companion skill, **VideoExpress Prompt** (optional)

   Use the **chatgpt** zips, not the **claude** ones: the Claude build is worded for Claude.

2. Unzip each one. Inside is a `videoexpress-scripting` (or `videoexpress-prompt`) folder holding `SKILL.md` and a `references` folder.

3. Copy that folder into the `.agents\skills` folder in your user folder (`%USERPROFILE%\.agents\skills` on Windows, `~/.agents/skills` on a Mac), creating `.agents\skills` if it doesn't exist.

4. Start a new session. DeepSeek Harness picks new skill folders up without a restart.

To update, replace the folder with the one from the new release's zip. If you have both the plugin and a skill folder installed, the folder wins.

## Letting DeepSeek drive VideoExpress

The assisted and automatic [operating modes](Home#6-generate-choose-an-operating-mode) need an assistant that can control a browser. DeepSeek Harness has experimental browser plugins (for example Chrome DevTools), but the skill's browser workflow hasn't been tested with them yet. Until it has, use the manual mode: DeepSeek plans and writes every prompt, and you paste them into VideoExpress yourself.

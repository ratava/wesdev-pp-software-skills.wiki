# Install Artistly Picture Book

**Artistly Picture Book** is the third skill in this repo. It turns a story script, yours or written with you, into an illustrated children's picture book with pictures made in [Artistly](https://artistly.ai) (PaulPonna.com), and builds the Amazon KDP files: the paperback interior and wrap cover, the hardcover cover and a fixed-layout Kindle EPUB with alt text. It uses the same 67 style sheets and prompt rules as VideoExpress Scripting. The book builder is a page that runs in any web browser with nothing to install.

You need Artistly (a separate purchase) and a free Amazon KDP account.

It installs from the same place as VideoExpress Scripting. Pick your platform:

- [Claude Desktop](#claude-desktop), including [all three skills in one plugin](#all-three-skills-in-one-plugin-claude)
- [ChatGPT](#chatgpt)
- [Grok](#grok)
- [Gemini](#gemini)
- [DeepSeek](#deepseek)

See [Requirements and Recommendations](Requirements-and-Recommendations) for what each platform needs.

## Claude Desktop

Plugins need a paid Claude plan (Pro, Max, Team or Enterprise).

1. Open Claude Desktop and click **Plugins** in the left sidebar under Customize.
2. If you haven't added the marketplace yet, choose **+ Add**, then **Add Marketplace**, enter the source below and click **Sync**.

   ```
   ratava/wesdev-pp-software-skills
   ```

3. Open the **Discover** tab at the top of the Plugins page. **Artistly Picture Book** is listed there (under **New plugins** when it's new, or search for "Artistly"), from **wesdev-pp-software-skills** (or **videoexpress-scripting-skill** if you added the marketplace before the repo was renamed in December 2026).
4. Click **+** on it to install.
5. Start a chat and try: *"Here's my story script. Help me make it into a picture book with Artistly."*

**Already have a VideoExpress skill?** Updating your installed plugins doesn't add new ones from the same marketplace, so use **Discover** as above; there's no need to add the marketplace again.

Updates arrive automatically while **Sync automatically** is left on. Screenshots of the marketplace steps are on [Install in Claude Desktop](Install-Claude-Desktop).

### All three skills in one plugin (Claude)

The Claude marketplace also lists **wesdev-pp-software-skills**: VideoExpress Scripting, VideoExpress Prompt and Artistly Picture Book in one install. Install it **instead of** the separate plugins, not as well, or you get two copies of each skill. If you already have the separate plugins, uninstall them first, then click **+** on **wesdev-pp-software-skills** in **Discover**.

## ChatGPT

1. In ChatGPT, open **Settings → Plugins**.
2. If you already installed a VideoExpress skill, the marketplace is already added: skip to step 4.
3. Otherwise click **Add → Add a Marketplace** and enter **ratava/wesdev-pp-software-skills** as the source.
4. Open the **Personal** tab and click **+** next to **Artistly Picture Book**.
5. Start a chat and try: *"Here's my story script. Help me make it into a picture book with Artistly."*

If the marketplace doesn't show it, update the marketplace first. Screenshots of the marketplace steps are on [Install in ChatGPT](Install-ChatGPT).

## Grok

Grok skills are available on the free trial and paid plans only. Grok installs the skill itself from GitHub; nothing needs installing on your computer.

1. Start a chat with Grok and paste:

   ```
   Install this skill into my skill library from GitHub. The link is one skill folder (SKILL.md plus its references and scripts folders); install only this folder:
   https://github.com/ratava/wesdev-pp-software-skills/tree/main/chatgpt-artistly/skills/artistly-picture-book
   ```

   Use this folder link, not the repo's home page: the repo also holds a Claude build with the same name.

2. When Grok asks whether it should check for updates regularly, answer **yes**.
3. Start a new chat and try: *"Here's my story script. Help me make it into a picture book with Artistly."*

## Gemini

Gemini skills need you to be 18 or over, signed in, with Keep Activity on.

1. Download `artistly-picture-book-chatgpt.zip` from the [latest release](https://github.com/ratava/wesdev-pp-software-skills/releases/latest) and **unzip it**. Upload the `artistly-picture-book` folder inside it, not the zip: Gemini needs `SKILL.md` at the top of what you upload.
2. At [gemini.google.com](https://gemini.google.com) or in the Gemini app on Mac, open **Customize → Skills**, click **Create → Upload**, select the folder and click **Create**.
3. Start a new chat and try: *"Here's my story script. Help me make it into a picture book with Artistly."*

In Gemini CLI instead:

```
gemini skills install https://github.com/ratava/wesdev-pp-software-skills.git --path chatgpt-artistly/skills/artistly-picture-book
```

Updating, and step-by-step detail: [Install in Gemini](Install-Gemini).

## DeepSeek

The DeepSeek Harness plugin serves all three skills. If you installed it before, update it from GitHub; otherwise add `github:ratava/wesdev-pp-software-skills` on the Plugins page. Or copy the `artistly-picture-book` folder from `artistly-picture-book-chatgpt.zip` into `~/.agents/skills/`. Steps: [Install in DeepSeek](Install-DeepSeek).

## Building the book

When the pictures are done, the skill gives you `book-builder.html`. Open it in your web browser, click **Choose folder** and pick the book folder; it makes the KDP files on your computer and nothing is uploaded. The skill walks you through each step and the KDP upload.

# Install via marketplace in Claude Desktop

▶ **Watch in the Getting Started video:** [Install in Claude Desktop (3:24)](https://youtu.be/m2EIdxODc9w?t=204)

Claude Desktop can add this repo as a **personal plugin marketplace** and install the VideoExpress Scripting skill from it. You only do the marketplace step once; after that the skill appears in the plugin list like any other.

**Before you start:** you need the Claude Desktop app (Windows or macOS) on a **paid Claude plan** (Pro, Max, Team or Enterprise), because plugins aren't available on Free. On Free, upload the zip instead; see [Requirements and Recommendations](Requirements-and-Recommendations). The marketplace is public, so no GitHub sign-in is needed.

1. Open Claude Desktop and click **Plugins** in the left sidebar under Customize.
<img width="1273" height="960" alt="VE_Claude_Plugins" src="https://github.com/user-attachments/assets/9a1a4f99-1633-4786-9ce6-e73c949e2983" />

2. Choose **+ Add**.
<img width="1265" height="327" alt="VE_Claude_Plugins_Add" src="https://github.com/user-attachments/assets/39feff3e-de8e-474c-a84b-129f8cb5ed57" />

3. Choose **Add Marketplace**.
<img width="938" height="213" alt="VE_Claude_Plugins_Add_Marketplace" src="https://github.com/user-attachments/assets/183488bf-5016-498a-bfed-e20c09d6e051" />

4. Enter the source and click **Sync**:

```
ratava/videoexpress-scripting-skill
```

<img width="726" height="399" alt="VE_Claude_Marketplace" src="https://github.com/user-attachments/assets/b7775ac2-9fe7-4ee5-935d-ae6dc97a6041" />

5. The **VideoExpress Scripting** marketplace now appears in your list. Open it and click **Install** on **VideoExpress Scripting**.

<img width="899" height="130" alt="VE_Claude_Marketplace_add" src="https://github.com/user-attachments/assets/dae849a7-b213-410b-8e0f-a1cb3eb81ad9" />

6. The plugin should now be installed and enabled. Start a chat and try: *"I've got an idea for a VideoExpress video. Help me plan it."*

<img width="1271" height="699" alt="VE_Claude_Installed" src="https://github.com/user-attachments/assets/de56e8d7-e6f8-4275-8776-b413887b46ee" />

## Updating

Providing the **Sync automatically** option was not turned off in the **Add Marketplace** screen the skill will be updated automatically when a new version is released.

## If something doesn't work
- **The Plugins section is greyed out or the marketplace list is empty.** Plugins aren't available on your plan or workspace yet, or `plugins.claude.ai` isn't reachable from your network. Restart the app and try again; if it persists, use the zip install on the [Home page](Home#1-install) instead.
- **"Marketplace sync failed."** Check the source is exactly `ratava/videoexpress-scripting-skill` with no `https://` or trailing slash.
- **Claude in Chrome** is only needed if you want Claude to drive app.videoexpress.ai for you. Planning and prompt writing work without it.

# Install via marketplace in Claude Desktop

Claude Desktop can add this repo as a **personal plugin marketplace** and install the VideoExpress Scripting skill from it. You only do the marketplace step once; after that the skill appears in the plugin list like any other.

**Before you start:** you need the Claude Desktop app (Windows or macOS) on a plan with plugins enabled. The marketplace is public, so no GitHub sign-in is needed.

1. Open Claude Desktop and click **Customize** in the left sidebar.

<!-- screenshot: left sidebar with Customize highlighted -->
<img alt="Claude Desktop sidebar with Customize highlighted" src="" />

2. Scroll to **Personal plugins** and click the **+** button next to it.

<!-- screenshot: Personal plugins heading with the + button -->
<img alt="Personal plugins section with the plus button" src="" />

3. Choose **Browse plugins**.

<!-- screenshot: the menu that opens from +, showing Browse plugins -->
<img alt="Browse plugins option" src="" />

4. Choose **Add Marketplace**.

<!-- screenshot: the Add Marketplace control in the plugin browser -->
<img alt="Add Marketplace option" src="" />

5. Enter the source and click **Sync**:

```
ratava/videoexpress-scripting-skill
```

<!-- screenshot: Add Marketplace dialog with the source filled in -->
<img alt="Add Marketplace dialog with ratava/videoexpress-scripting-skill entered" src="" />

6. The **VideoExpress Scripting** marketplace now appears in your list. Open it and click **Install** on **VideoExpress Scripting**.

<!-- screenshot: the marketplace listing with the Install button -->
<img alt="VideoExpress Scripting plugin with the Install button" src="" />

7. The plugin should now be installed and enabled. Start a chat and try: *"I've got an idea for a VideoExpress video. Help me plan it."*

<!-- screenshot: the installed plugin showing as enabled -->
<img alt="VideoExpress Scripting installed and enabled" src="" />

## Updating

Claude Desktop does not yet update marketplace plugins in place. When a new version is released, remove the plugin (open it in Personal plugins and choose remove or uninstall), then install it again from the marketplace. The marketplace entry itself stays; you don't need to add it again.

## If something doesn't work

- **The Plugins section is greyed out or the marketplace list is empty.** Plugins aren't available on your plan or workspace yet, or `plugins.claude.ai` isn't reachable from your network. Restart the app and try again; if it persists, use the zip install on the [Home page](Home#1-install) instead.
- **"Marketplace sync failed."** Check the source is exactly `ratava/videoexpress-scripting-skill` with no `https://` or trailing slash.
- **Claude in Chrome** is only needed if you want Claude to drive app.videoexpress.ai for you. Planning and prompt writing work without it.

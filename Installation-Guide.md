# Installation Guide

This page covers how to download and install the Auto AnimTree Creator plugin in your Godot project.

## Method 1: From Asset Library (Recommended)

1. **Open Godot Engine**
2. **Navigate to AssetLib**
   - Click the "AssetLib" tab at the top of the editor
3. **Search for Plugin**
   - Type "Auto AnimTree Creator" in the search bar
   - Press Enter
4. **Download Plugin**
   - Click on the plugin result
   - Click "Download" button
   - Click "Install" when download completes
5. **Enable Plugin**
   - Go to Project > Project Settings
   - Click on the "Plugins" tab
   - Find "Auto AnimTree Creator"
   - Check the "Enable" checkbox

## Method 2: Manual Installation

1. **Download Plugin**
   - Go to the GitHub repository
   - Click "Code" > "Download ZIP"
   - Extract the ZIP file

2. **Copy to Project**
   - Navigate to your Godot project folder
   - Create an `addons` folder if it doesn't exist
   - Copy the `auto_animtree_plugin` folder inside `addons/`
   
   Your structure should look like:
   ```
   your_project/
   ├── addons/
   │   └── auto_animtree_plugin/
   │       ├── plugin.cfg
   │       ├── plugin_main.gd
   │       └── ...
   ```

3. **Enable Plugin**
   - Open your project in Godot
   - Go to Project > Project Settings
   - Click on the "Plugins" tab
   - Find "Auto AnimTree Creator"
   - Check the "Enable" checkbox

## Verify Installation

After installation, you should see:
- A new "Auto AnimTree" button in the top toolbar
- No error messages in the Output panel

## Troubleshooting Installation

**Plugin button not appearing:**
- Restart Godot completely
- Check that plugin files are in the correct folder structure
- Verify the plugin is enabled in Project Settings

**Error messages on startup:**
- Make sure you're using Godot 4.0 or higher
- Check that all plugin files were copied correctly
- Try disabling and re-enabling the plugin

## Next Steps

Once installed, proceed to [[Basic Setup](https://claude.ai/chat/Basic-Setup)](Basic-Setup) to prepare your character scene for the plugin.
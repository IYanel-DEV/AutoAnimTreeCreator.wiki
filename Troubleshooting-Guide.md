# Troubleshooting Guide

This page addresses common issues you might encounter when using the Auto AnimTree Creator plugin.

## Plugin Installation Issues

### "Auto AnimTree" Button Not Visible

**Problem:** The plugin button doesn't appear in the toolbar after installation.

**Solutions:**
1. **Check Plugin Status**
   - Go to Project > Project Settings > Plugins
   - Find "Auto AnimTree Creator" 
   - Ensure it's enabled (checkbox checked)

2. **Restart Godot**
   - Close Godot completely
   - Reopen your project
   - Check if button appears

3. **Verify Installation**
   - Check that plugin files are in `addons/auto_animtree_plugin/`
   - Ensure `plugin.cfg` file exists
   - Try disabling and re-enabling the plugin

### Plugin Activation Errors

**Problem:** Error messages when enabling the plugin.

**Solutions:**
- Ensure you're using Godot 4.0 or higher
- Check that all plugin files were copied correctly
- Look for typos in folder names
- Verify file permissions

## Scene Setup Issues

### "Failed to Load Scene" Error

**Problem:** Plugin can't find or load your character scene.

**Solutions:**
1. **Check Scene File**
   - Ensure scene file has .tscn extension
   - Try opening the scene manually to verify it loads
   - Save the scene if it has unsaved changes

2. **Scene Location**
   - Plugin searches the entire project
   - Avoid special characters in scene names
   - Click "Refresh" button in plugin dialog

### "AnimationPlayer Not Found" Error

**Problem:** Plugin can't detect the AnimationPlayer in your scene.

**Solutions:**
1. **Verify AnimationPlayer Exists**
   - Open your scene
   - Check that AnimationPlayer node exists
   - Ensure it's a child of the scene root or nested inside

2. **Check AnimationPlayer Content**
   - AnimationPlayer must contain at least one animation
   - Animations must be properly imported
   - Try creating a simple test animation

3. **Node Name Issues**
   - AnimationPlayer can have any name
   - Plugin searches by node type, not name
   - Avoid duplicate AnimationPlayer nodes

## Animation Selection Issues

### Animation Dropdowns Empty or Disabled

**Problem:** Animation selection dropdowns show no animations or are disabled.

**Solutions:**
1. **Select Scene First**
   - Choose your player scene from the first dropdown
   - AnimationPlayer dropdown will then become enabled
   - Animation options appear after selecting AnimationPlayer

2. **Check Animation Import**
   - Verify animations imported correctly with your model
   - Re-import model with animation import enabled
   - Check FileSystem dock for animation files

3. **Animation Names**
   - Animations can have any name
   - Plugin lists all animations from AnimationPlayer
   - No specific naming convention required

### "Please Select at Least One Animation" Error

**Problem:** Create button doesn't work even with animations selected.

**Solutions:**
- Ensure at least one dropdown is NOT set to "None"
- Check that dropdowns show actual animation names
- Try selecting a basic animation like idle first

## Input Action Issues

### Input Actions Not Working After Generation

**Problem:** Generated input actions don't appear or don't work.

**Solutions:**
1. **Required Steps After Generation**
   - Save your project (Ctrl+S)
   - Close Godot completely
   - Reopen the project
   - Check Project > Project Settings > Input Map

2. **Manual Verification**
   - Go to Project Settings > Input Map
   - Look for new actions: move_left, move_right, etc.
   - If missing, try generating again

3. **Project Reload Issues**
   - Some systems require additional restart
   - Try restarting computer if persistent
   - Check file permissions on project.godot

### Input Actions Already Exist

**Problem:** Plugin reports actions already exist.

**Solutions:**
- This is normal behavior - plugin won't overwrite existing actions
- Check Input Map to see current bindings
- You can manually modify existing actions if needed

## Creation Process Issues

### "Failed to Save Scene" Error

**Problem:** Plugin can't save the modified scene.

**Solutions:**
1. **File Permissions**
   - Ensure scene file isn't read-only
   - Check folder permissions
   - Try saving scene manually first

2. **Scene Lock Issues**
   - Close the scene if it's currently open
   - Ensure no other processes are using the file
   - Try creating in a different location

### AnimationTree Not Appearing

**Problem:** Generated AnimationTree doesn't show up in scene.

**Solutions:**
1. **Scene Refresh**
   - Close and reopen the scene
   - Check the Remote Inspector
   - Look for AnimationTree node in scene tree

2. **Manual Check**
   - Open scene in text editor
   - Look for AnimationTree references
   - Try reimporting the scene

### Controller Script Issues

**Problem:** PlayerController.gd has errors or doesn't work.

**Solutions:**
1. **Path Issues**
   - Check that AnimTreeList folder was created
   - Verify PlayerController.gd exists
   - Ensure script has correct references

2. **Script Attachment**
   - Script must be attached to CharacterBody3D root
   - Check script path in Inspector
   - Try manually loading the script

## Generated System Issues

### Character Not Moving

**Problem:** Character controller doesn't respond to input.

**Solutions:**
1. **Input Actions**
   - Verify input actions were generated
   - Test actions in Input Map
   - Ensure project was reloaded after generation

2. **Script Issues**
   - Check that controller script is attached
   - Look for errors in debugger
   - Verify AnimationTree path in script

3. **Physics Setup**
   - Ensure CharacterBody3D has CollisionShape3D
   - Check that collision shape is properly configured
   - Verify character isn't stuck in geometry

### Animations Not Playing

**Problem:** Character moves but animations don't change.

**Solutions:**
1. **AnimationTree Setup**
   - Check AnimationTree is active
   - Verify anim_player property is set correctly
   - Ensure state machine has states

2. **Script References**
   - Verify @onready variables find correct nodes
   - Check animation_tree and state_machine references
   - Look for path errors in console

### Transitions Too Fast/Slow

**Problem:** Animation transitions don't look right.

**Solutions:**
- Edit transition times in AnimationTree
- Modify crossfade values in generated states
- Adjust timing in controller script parameters

## Performance Issues

### Plugin Runs Slowly

**Problem:** Plugin takes a long time to process.

**Solutions:**
- Large projects may take longer to scan
- Close unnecessary scenes and resources
- Try on a smaller test project first

## Getting Additional Help

If these solutions don't resolve your issue:

1. **Check Console Output**
   - Look for specific error messages
   - Note any warnings or debug output
   - Include these in bug reports

2. **Create Minimal Test Case**
   - Try with simple scene and basic animations
   - Isolate the specific problem
   - Test with different character models

3. **Report Issues**
   - Post on GitHub repository
   - Include Godot version and OS
   - Attach error messages and screenshots
   - Provide steps to reproduce

4. **Community Support**
   - Check GitHub discussions
   - Ask on Godot community forums
   - Search for similar issues
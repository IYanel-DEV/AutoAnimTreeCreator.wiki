# Quick Start Tutorial

This tutorial will walk you through using the Auto AnimTree Creator plugin from start to finish, following the complete workflow.

## Prerequisites

Before starting, make sure you have:
- Auto AnimTree Creator plugin installed and enabled
- A character scene with CharacterBody3D root and AnimationPlayer
- Character animations loaded in the AnimationPlayer

## Step 1: Launch the Plugin

1. **Open the Plugin**
   - Look for the "Auto AnimTree" button in the top toolbar (top right area)
   - Click the button to open the plugin dialog

## Step 2: Select Your Scene and AnimationPlayer

1. **Select Player Scene**
   - In the dialog, find the "Player Scene" dropdown
   - Click it and select your character scene from the list
   - If your scene doesn't appear, click the "Refresh" button

2. **Select AnimationPlayer**
   - After selecting your scene, the "AnimationPlayer" dropdown will become enabled
   - Click it and choose your AnimationPlayer from the list
   - The plugin will automatically scan for AnimationPlayers in your scene

## Step 3: Generate Input Actions (Optional but Recommended)

1. **Auto Generate Inputs**
   - Click the "Auto Generate Input Actions" button
   - This creates standard movement inputs like:
     - move_left, move_right, move_forward, move_back
     - jump, run, crouch, attack, block, dodge

2. **Save and Reload Project**
   - **IMPORTANT:** Save everything (Ctrl+S)
   - Close Godot completely
   - Reopen your project
   - Go to Project > Project Settings > Input Map
   - Verify the new input actions are there

3. **Return to Plugin**
   - Click "Auto AnimTree" button again
   - Re-select your player scene
   - Re-select your AnimationPlayer

## Step 4: Configure Animations

Now you'll see a list of animation categories with dropdown menus:

1. **Select Animations**
   - Go through each category (Basic, Walking, Running, etc.)
   - For each animation type you want to use:
     - Click the dropdown menu
     - Select the corresponding animation from your AnimationPlayer
     - Leave unwanted animations set to "None"

2. **Recommended Minimum Setup**
   - **Basic States:** Select an animation for "Idle"
   - **Walking:** Select animations for directional movement
   - Add any other animations you have available

3. **Animation Categories Available:**
   - **Basic States:** idle
   - **Walking:** walk_forward, walk_backward, walk_left, walk_right
   - **Running:** run_forward, run_backward, run_left, run_right
   - **Crouching:** crouch_idle, crouch_forward, etc.
   - **Aerial:** jump, fall, land
   - **Combat:** attack_1, attack_2, attack_3, block, dodge
   - **Special:** climb, swim, slide

## Step 5: Create the Animation System

1. **Generate Everything**
   - Click "Create AnimationTree & Controller" button
   - Wait for the process to complete
   - You should see success messages in the output

2. **What Gets Created:**
   - AnimationTree node added to your scene
   - Complete state machine with transitions
   - Blend spaces for directional movement
   - New folder "AnimTreeList" in your project

## Step 6: Apply the Controller Script

After the plugin finishes, you'll notice:

1. **New AnimationTree in Scene**
   - Your player scene now has an AnimationTree node
   - It's configured and ready to use

2. **Generated Files**
   - New folder: `res://AnimTreeList/`
   - Contains: `PlayerController.gd`

3. **Attach the Controller**
   - Select your Player (CharacterBody3D) node
   - In the Inspector, find the Script section
   - Click the script icon and choose "Load"
   - Navigate to `res://AnimTreeList/PlayerController.gd`
   - Click "Open"

## Step 7: Test Your Character

1. **Run the Scene**
   - Press F6 or click "Play Scene"
   - Your character should be controllable immediately

2. **Default Controls**
   - WASD or Arrow Keys: Movement
   - Shift: Run
   - Space: Jump
   - C: Crouch
   - E: Attack
   - Q: Block
   - X: Dodge

## What You've Accomplished

Your character now has:
- Complete animation state machine
- Smooth transitions between states
- Directional movement with blend spaces
- Combat system with proper timing
- Physics-based movement
- Customizable parameters

## Using Your Own Controller (Alternative)

If you prefer to use your own controller script instead of the generated one:

1. Keep the generated AnimationTree (don't delete it)
2. Use your own script on the CharacterBody3D
3. Reference the AnimationTree in your script:
   ```gdscript
   @onready var animation_tree: AnimationTree = $AnimationTree
   @onready var state_machine = animation_tree.get("parameters/playback")
   ```
4. Use `state_machine.travel("state_name")` to control animations

## Congratulations!

You now have a fully functional character with professional-grade animation system. Your character is ready to use in your game immediately!

## Next Steps

- [[Customize the Controller](https://claude.ai/chat/Player-Controller-Script)](Player-Controller-Script) to modify movement parameters
- [[Understand the AnimationTree](https://claude.ai/chat/Understanding-AnimationTree)](Understanding-AnimationTree) to see how it works
- [[Add More Animations](https://claude.ai/chat/Animation-Selection)](Animation-Selection) by re-running the plugin

## Troubleshooting

If something doesn't work:
- Check the [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting) page
- Verify all steps were followed correctly
- Make sure input actions were generated and project was reloaded
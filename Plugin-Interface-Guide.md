# Plugin Interface Guide

This page explains each section of the Auto AnimTree Creator dialog and how to use all the features effectively.

## Accessing the Plugin

Click the **"Auto AnimTree"** button in Godot's top toolbar to open the plugin dialog.

## Dialog Sections

### Scene Selection Section

**Player Scene Dropdown**
- Lists all .tscn files in your project
- Select the scene containing your character
- Click "Refresh" if your scene doesn't appear

**AnimationPlayer Dropdown**  
- Automatically populated after selecting a scene
- Shows all AnimationPlayer nodes found in the selected scene
- Displays the node path for clarity: `AnimationPlayer (Root/Path/To/Node)`

### Input Actions Section

**Auto Generate Input Actions Button**
- Creates standard movement and combat input actions
- Generates these actions:
  - `move_left` (A, Left Arrow)
  - `move_right` (D, Right Arrow)  
  - `move_forward` (W, Up Arrow)
  - `move_back` (S, Down Arrow)
  - `jump` (Space)
  - `run` (Shift)
  - `crouch` (C)
  - `attack` (E)
  - `block` (Q)
  - `dodge` (X)

**Important Note:** After generating input actions, you must save and reload your project for them to take effect.

### Animation Selection Section

This is the main section where you configure which animations to use. It's organized into logical categories:

#### Basic States
- **Idle Animation:** The default state when not moving

#### Walking
- **Walk Forward:** Forward movement animation
- **Walk Backward:** Backward movement animation
- **Walk Left:** Left strafe animation
- **Walk Right:** Right strafe animation

*Note: If you have all 4 directional walk animations, the plugin creates a 2D blend space for smooth directional movement.*

#### Running
- **Run Forward:** Sprint forward animation
- **Run Backward:** Sprint backward animation  
- **Run Left:** Sprint left animation
- **Run Right:** Sprint right animation

*Note: Like walking, having all 4 directions creates a blend space.*

#### Crouching
- **Crouch Idle:** Stationary crouch pose
- **Crouch Forward:** Crouched movement forward
- **Crouch Backward:** Crouched movement backward
- **Crouch Left:** Crouched movement left
- **Crouch Right:** Crouched movement right

#### Aerial
- **Jump Animation:** Upward jump motion
- **Fall Animation:** Falling through air
- **Land Animation:** Landing impact

#### Combat
- **Attack 1:** Primary attack animation
- **Attack 2:** Secondary attack animation
- **Attack 3:** Third attack animation
- **Block:** Defensive blocking pose
- **Dodge:** Evasive roll or sidestep

#### Special
- **Climb Animation:** Wall/ladder climbing
- **Swim Animation:** Swimming motion
- **Slide Animation:** Sliding movement

### Animation Dropdown Behavior

Each animation dropdown:
- Shows "None" by default (animation won't be used)
- Lists all animations from the selected AnimationPlayer
- Can be left as "None" if you don't have that type of animation
- Automatically updates when you change the AnimationPlayer selection

## Usage Tips

### Minimum Requirements
You need at least ONE animation selected to create the system. The plugin will:
- Prioritize "idle" as the starting state
- Fall back to "crouch_idle" if no idle animation
- Use the first selected animation if neither idle animation is available

### Recommended Setup
For a basic character controller, select:
- **Idle** animation (required)
- **Walk Forward** (recommended)
- Any additional animations you have

### Advanced Setup
For a full-featured character:
- Select animations in multiple categories
- Include directional movement for smooth locomotion
- Add combat animations for action games
- Include aerial animations for platformers

### Blend Space Creation
The plugin automatically creates 2D blend spaces when you have:
- All 4 walking directions (creates walk_blend_space)
- All 4 running directions (creates run_blend_space)  
- All 4 crouching directions (creates crouch_blend_space)

## Create Button

**"Create AnimationTree & Controller" Button**
- Only enabled when at least one animation is selected
- Generates the complete animation system
- Creates the player controller script
- Saves everything automatically

## Dialog Features

### Window Controls
- **Resizable:** Drag corners to resize the dialog
- **Scrollable:** Animation selection area scrolls for long lists
- **Persistent:** Dialog remembers selections during the session

### Error Handling
The plugin provides clear error messages for:
- Invalid scene files
- Missing AnimationPlayers
- No animations selected
- File save errors

## Closing the Dialog

Click the X button or click "Create AnimationTree & Controller" to close the dialog. The dialog will also close automatically after successful creation.

## Next Steps

After using the interface successfully, learn about the [[Generated Content](https://claude.ai/chat/Understanding-AnimationTree)](Understanding-AnimationTree) or check the [[Player Controller Script](https://claude.ai/chat/Player-Controller-Script)](Player-Controller-Script) documentation.
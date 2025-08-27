# AutoAnimTreeCreator Wiki

Welcome to the AutoAnimTreeCreator wiki! This comprehensive guide will walk you through every step of using the plugin to create professional animation systems for your 3D characters.

## Table of Contents

1. [[Getting Started](https://claude.ai/chat/0da506ec-deec-470b-8982-472ef85a2198#getting-started)](#getting-started)
2. [[Scene Setup](https://claude.ai/chat/0da506ec-deec-470b-8982-472ef85a2198#scene-setup)](#scene-setup)
3. [[Plugin Interface](https://claude.ai/chat/0da506ec-deec-470b-8982-472ef85a2198#plugin-interface)](#plugin-interface)
4. [[Input Generation](https://claude.ai/chat/0da506ec-deec-470b-8982-472ef85a2198#input-generation)](#input-generation)
5. [[Animation Configuration](https://claude.ai/chat/0da506ec-deec-470b-8982-472ef85a2198#animation-configuration)](#animation-configuration)
6. [[Final Setup](https://claude.ai/chat/0da506ec-deec-470b-8982-472ef85a2198#final-setup)](#final-setup)
7. [[Troubleshooting](https://claude.ai/chat/0da506ec-deec-470b-8982-472ef85a2198#troubleshooting)](#troubleshooting)

---

## Getting Started

### Step 1: Download and Install Plugin

1. Download the AutoAnimTreeCreator plugin from the Godot Asset Library or GitHub
2. Extract the plugin to your project's `addons/` folder
3. Go to **Project Settings → Plugins** and enable "Auto AnimationTree Creator"
4. You should see the **Auto AnimTree** button appear in the toolbar

---

## Scene Setup

### Step 2: Prepare Your 3D Character

Before using the plugin, you need a properly structured 3D character scene:

#### Required Scene Structure:
```
PlayerScene.tscn
└── Player (CharacterBody3D) ← Root Node
    ├── MeshInstance3D (your 3D model)
    ├── CollisionShape3D (collision for physics)
    └── AnimationPlayer (contains all animations)
```

#### Key Requirements:
- **Root Node**: Must be `CharacterBody3D`
- **3D Model**: Import your character with animations
- **AnimationPlayer**: Contains all character animations
- **CollisionShape3D**: Add if needed for physics collision

### Setting Up Your Character:
1. Create a new 3D scene
2. Add `CharacterBody3D` as root node
3. Add your 3D character model as `MeshInstance3D` child
4. Add `CollisionShape3D` child if needed
5. Ensure `AnimationPlayer` is present with all animations loaded
6. Save the scene (e.g., `PlayerScene.tscn`)

---

## Plugin Interface

### Step 3: Launch AutoAnimTree Creator

1. Click the **Auto AnimTree** button in the top toolbar
2. The plugin dialog will open with several sections:

#### Scene Selection Section:
- **Player Scene**: Dropdown showing all `.tscn` files in project
- **AnimationPlayer**: Dropdown showing all AnimationPlayer nodes in selected scene
- **Refresh**: Updates the scene list

#### Input Actions Section:
- **Auto Generate Input Actions**: Creates standard movement controls
- Information about which inputs will be created

#### Animation Selection Section:
- Multiple categories of animations to configure
- Dropdowns for each animation type

---

## Input Generation

### Step 4: Generate Input Actions (Optional but Recommended)

#### Creating Input Actions:
1. In the plugin dialog, find the "Input Actions" section
2. Click **Auto Generate Input Actions**
3. The plugin will create these input actions:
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

#### Important: Project Reload Required
1. **Save everything** in your project (Ctrl+S)
2. **Reload the project** (close and reopen Godot)
3. Verify inputs in **Project Settings → Input Map**
4. **Reopen the AutoAnimTree Creator** after reload

---

## Animation Configuration

### Step 5: Configure Your Animations

After reopening the plugin (if you generated inputs):

#### Scene Selection (Again):
1. Select your **Player Scene** from dropdown
2. Select your **AnimationPlayer** from dropdown
3. Animation options will become available

#### Animation Categories:

**Basic States:**
- `idle`: Main idle animation

**Walking:**
- `walk_forward`: Forward walking
- `walk_backward`: Backward walking  
- `walk_left`: Left strafe walking
- `walk_right`: Right strafe walking

**Running:**
- `run_forward`: Forward running
- `run_backward`: Backward running
- `run_left`: Left strafe running
- `run_right`: Right strafe running

**Crouching:**
- `crouch_idle`: Stationary crouch
- `crouch_forward`: Crouch forward movement
- `crouch_backward`: Crouch backward movement
- `crouch_left`: Crouch left movement
- `crouch_right`: Crouch right movement

**Aerial:**
- `jump`: Jump animation
- `fall`: Falling animation
- `land`: Landing animation

**Combat:**
- `attack_1`: First attack animation
- `attack_2`: Second attack animation
- `attack_3`: Third attack animation
- `block`: Block/defend animation
- `dodge`: Dodge roll animation

**Special:**
- `climb`: Climbing animation
- `swim`: Swimming animation
- `slide`: Sliding animation

#### Selecting Animations:
1. For each category, choose the appropriate animation from your AnimationPlayer
2. Select "None" if you don't have that specific animation
3. You must select **at least one animation** to proceed

---

## Final Setup

### Step 6: Create AnimationTree System

1. After configuring animations, click **Create AnimationTree & Controller**
2. The plugin will generate:
   - `AnimationTree` node in your scene
   - Complete state machine with transitions
   - Blend spaces for directional movement
   - `AnimTreeList/PlayerController.gd` script file

### Step 7: Apply Controller Script

#### Your Scene Structure After Generation:
```
Player (CharacterBody3D)
├── MeshInstance3D
├── CollisionShape3D
├── AnimationPlayer (existing)
└── AnimationTree (generated)
```

#### New Files Created:
- `AnimTreeList/` folder in project root
- `PlayerController.gd` inside the folder

#### Attach the Controller:
1. Select your root `CharacterBody3D` node
2. In the Inspector, click the script icon
3. Click **Load** and select `AnimTreeList/PlayerController.gd`
4. The script is now attached to your player

### Alternative: Use Your Own Controller
If you prefer using your own controller script:
- Study the generated `PlayerController.gd` for reference
- Copy the animation state management logic
- Adapt it to your existing controller

---

## Final Result

### What You Now Have:

**Complete Animation System:**
- Organized state machine with smart transitions
- 2D blend spaces for smooth directional movement
- Priority-based state switching (Combat → Aerial → Movement → Idle)
- Proper crossfade timing between states

**Ready-to-Use Controller:**
- Full 3D movement with physics
- Jump and gravity handling
- Combat system with attack timing
- Crouch and run mechanics
- Input handling for all generated actions

**Professional Structure:**
- Clean, organized code
- Extensible animation system
- Performance-optimized transitions
- Easy to customize and modify

### Congratulations!

Your character now has a complete, professional animation system. Run the scene and test all the movement controls. The character should smoothly transition between all animation states based on player input.

---

## Troubleshooting

### Common Issues:

**Plugin button not showing:**
- Ensure plugin is enabled in Project Settings → Plugins
- Restart Godot after installation

**No animations in dropdowns:**
- Verify AnimationPlayer has animations loaded
- Check that scene structure matches requirements
- Try clicking Refresh button in scene selection

**Input actions not working after generation:**
- Save project completely before reloading
- Close and reopen Godot project
- Check Project Settings → Input Map to verify inputs exist
- Reopen plugin and reconfigure after reload

**Controller script errors:**
- Ensure root node is CharacterBody3D
- Verify AnimationTree path in generated script
- Check that all referenced nodes exist in scene

**Animations not playing:**
- Verify AnimationTree is active in Inspector
- Check that correct AnimationPlayer is referenced
- Ensure animation names match exactly

**Character not moving:**
- Confirm input actions were generated correctly
- Check that CharacterBody3D physics are set up
- Verify CollisionShape3D is configured properly

### Need Help?

If you encounter issues not covered here:
1. Check the GitHub repository for known issues
2. Review the generated code for any obvious problems
3. Test with a simple character first before using complex models
4. Report bugs with specific error messages and reproduction steps
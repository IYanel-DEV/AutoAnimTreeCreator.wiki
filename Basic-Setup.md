# Basic Setup

This page covers how to prepare your character scene before using the Auto AnimTree Creator plugin.

## Scene Requirements

### 1. Get a 3D Character Model

You need a 3D character model that includes:
- **Mesh/Model** - Your character's visual representation
- **AnimationPlayer** - With your character animations already imported

Popular sources for animated characters:
- Mixamo (free rigged characters with animations)
- Unity Asset Store
- Sketchfab
- Your own custom models

### 2. Create the Scene Structure

Your scene should follow this hierarchy:

```
Player (CharacterBody3D) ← Root Node
├── MeshInstance3D ← Your character model
├── CollisionShape3D ← Physics collision (if needed)
└── AnimationPlayer ← Contains your animations
```

### Step-by-Step Scene Creation

1. **Create New Scene**
   - File > New Scene
   - Add a CharacterBody3D node as the root
   - Rename it to "Player" (or your preferred name)

2. **Add Character Model**
   - Right-click the Player node
   - Add Child > MeshInstance3D
   - In the Inspector, set the Mesh property to your character model
   - OR drag your .glb/.fbx file into the scene

3. **Add Physics Collision**
   - Right-click the Player node  
   - Add Child > CollisionShape3D
   - In the Inspector, click the Shape dropdown
   - Create New > CapsuleShape3D (recommended for characters)
   - Adjust the shape to fit your character

4. **Verify AnimationPlayer**
   - Your imported character should already have an AnimationPlayer
   - If not, you may need to re-import your model with animations
   - Check that the AnimationPlayer has multiple animations loaded

### Animation Requirements

Your AnimationPlayer should contain animations for:
- Basic movements (idle, walk, run)
- Optional: jump, attack, crouch animations
- Animation names can be anything - the plugin will let you select them

## Scene Validation

Before using the plugin, verify:
- ✅ Root node is CharacterBody3D
- ✅ AnimationPlayer exists and has animations
- ✅ CollisionShape3D is properly sized
- ✅ Scene can be saved without errors

## Save Your Scene

1. **Save the Scene**
   - File > Save Scene
   - Choose a location (recommended: res://scenes/Player.tscn)
   - Give it a descriptive name

2. **Test the Scene**
   - Press F6 or click "Play Scene" button
   - Verify no error messages appear
   - The character should appear in the 3D view

## Common Issues

**AnimationPlayer not found:**
- Re-import your model with "Create Animation Player" enabled
- Check import settings in the FileSystem dock

**Collision not working:**
- Make sure CollisionShape3D is a child of CharacterBody3D
- Verify the Shape resource is assigned and properly sized

**Model appears black/invisible:**
- Check that materials are properly assigned
- Try different lighting in your scene

## Next Steps

Once your scene is properly set up, you're ready for the [[Quick Start Tutorial](https://github.com/IYanel-DEV/AutoAnimTreeCreator/wiki/Quick-Start-Tutorial)] to use the plugin!
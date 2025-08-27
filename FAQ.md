# Frequently Asked Questions

Here are answers to the most common questions about the Auto AnimTree Creator plugin.

## General Questions

### Q: What versions of Godot does this plugin support?
**A:** The plugin requires Godot 4.0 or higher. It will not work with Godot 3.x versions.

### Q: Does this work with 2D characters?
**A:** No, this plugin is specifically designed for 3D characters using CharacterBody3D. For 2D characters, you would need to manually create AnimationTree systems.

### Q: Can I use this with RigidBody3D or other physics bodies?
**A:** The generated controller script is designed for CharacterBody3D. You can use the generated AnimationTree with other node types, but you'll need to write your own controller script.

## Scene Setup Questions

### Q: My character model doesn't have separate animations - can I still use this?
**A:** The plugin requires an AnimationPlayer with multiple animations. If your character is a static mesh without animations, this plugin won't be useful. Consider importing animated models from sources like Mixamo.

### Q: Do my animations need specific names?
**A:** No, animations can have any names. The plugin lets you select which animation corresponds to each movement type through dropdown menus.

### Q: Can I add animations to the system later?
**A:** Yes, you can run the plugin again on the same scene. It will update the existing AnimationTree with new animations, but you may need to reconfigure your selections.

## Animation System Questions

### Q: What happens if I don't have all directional animations (forward, back, left, right)?
**A:** That's fine! The plugin adapts to whatever animations you have. If you only have forward movement, it will create a simple state without blend spaces. Blend spaces are only created when you have all 4 directional animations for a movement type.

### Q: Can I have multiple attack animations?
**A:** Yes, the plugin supports up to 3 attack animations (attack_1, attack_2, attack_3). The generated controller includes cycling between them.

### Q: How do I add custom animations that aren't in the predefined categories?
**A:** After generation, you can manually edit the AnimationTree to add custom states and transitions. The plugin provides a good foundation that you can extend.

## Input and Controls Questions

### Q: Can I change the input bindings?
**A:** Yes, after generating input actions, go to Project > Project Settings > Input Map to modify key bindings. You can change keys, add gamepad support, etc.

### Q: Do I have to use the auto-generated input actions?
**A:** No, the input generation is optional. You can create your own input actions or use existing ones. Just make sure your action names match what the controller script expects.

### Q: What if my game uses different input action names?
**A:** You can either rename your existing actions to match the standard names, or modify the generated controller script to use your action names.

## Generated Content Questions

### Q: Can I modify the generated PlayerController script?
**A:** Absolutely! The generated script is meant to be a starting point. You can customize movement speeds, add new features, modify behaviors, etc.

### Q: What if I want to use my own controller script instead?
**A:** You can use your own script with the generated AnimationTree. Just reference the AnimationTree node and use `state_machine.travel("state_name")` to control animations.

### Q: The generated folder is called "AnimTreeList" - can I rename it?
**A:** Yes, you can rename or move the folder after generation. Just update any script references accordingly.

### Q: Can I generate multiple character systems in the same project?
**A:** Yes, each time you run the plugin it creates a new AnimationTree for the selected scene. Different characters can have their own animation systems.

## Performance Questions

### Q: Will this impact my game's performance?
**A:** The generated system is optimized for performance. AnimationTree with state machines is the recommended approach for character animation in Godot and performs very well.

### Q: How many animations can the system handle?
**A:** The system scales well with any reasonable number of animations. More animations mean more states in the state machine, but this doesn't significantly impact performance.

## Customization Questions

### Q: Can I adjust transition times between animations?
**A:** Yes, you can modify transition times in the
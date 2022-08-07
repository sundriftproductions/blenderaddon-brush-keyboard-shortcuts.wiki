# Introduction

**brush-keyboard-shortcuts** is a Blender add-on that creates various labor-saving keyboard shortcuts for brushes.

To run this, make a keyboard shortcut in Blender and put in one of the following commands: 
* `wm.brush_keyboard_shortcuts_add_subtract_brush_blend` (for Texture Paint or Weight Paint mode)
* `wm.brush_keyboard_shortcuts_toggle_brush_strength` (for Particle Edit, Texture Paint, or Weight Paint mode)
* `wm.brush_keyboard_shortcuts_iterate_value_brush_strength` (for Weight Paint mode)

If you want to call these shortcuts manually from Python, use one of the following commands:

* `bpy.ops.wm.brush_keyboard_shortcuts_add_subtract_brush_blend()`
* `bpy.ops.wm.brush_keyboard_shortcuts_toggle_brush_strength()`
* `bpy.ops.wm.brush_keyboard_shortcuts_iterate_value_brush_strength()`

# Installation

1. Move the `brush_keyboard_shortcuts` directory inside Blender's `\scripts\addons\` directory, e.g. `C:\Programs\blender\2.93\scripts\addons\`.
2. Open Blender, then go to `Edit -> Preferences`. The Blender Preferences window will appear.
3. Click the `Add-ons` tab.
4. Search for the words `brush keyboard` and check the checkbox for `System: Brush Keyboard Shortcuts`.

![image](https://user-images.githubusercontent.com/11555816/183299778-e22db5b2-c16c-4556-96ce-8e51dc41d58e.png)

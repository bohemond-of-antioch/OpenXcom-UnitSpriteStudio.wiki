Alternate frames is a feature to support Y-Scripts.

## What it does
It allows replacing a specific frame-group with another frame-group. Frame-group is a group of 8 frames, one for each direction. It is defined by the root index of replaced frame and root index of the target frame.

_For example, to replace the body part in Drawing routine 0, you would define the alternate group thus:_  
_Replaced frame = 32 (this is given by the drawing routine)_  
_Target frame = 288 (this is the custom frame and is arbitrary)_

## Interface
<img width="682" height="745" alt="MainWindow" src="https://github.com/user-attachments/assets/c3f7d504-5216-4f7d-9ed1-7da4aece4984" />
<img width="682" height="745" alt="FramesApplied" src="https://github.com/user-attachments/assets/a8b57ef9-1385-4f87-a0fb-82c51b5f3d64" />

The frame-groups are represented in a list with checkboxes. The checkbox turns the group on or off, so you can work on multiple Alternate frames. If there is an overlap, the first item in the list has precedence.
### Add Alternate Frame
<img width="284" height="133" alt="AddWindow" src="https://github.com/user-attachments/assets/df650e64-f7a1-4fa8-b5e1-5a39f53a266f" />

After clicking the **Add** button, you are presented with a small dialog to define the base properties.
* Name - This is just for organization, optional.
* Replaced frame - The root index of the replaced frame-group.
* Target frame - The root index of the alternate frame.
* Copy origin - Checking this will copy the current content of the frame-group. **BEWARE! This overwrites the destination.**

When you add an alternate frame, the sprite will expand to accomodate the new frames. In case you checked the Copy origin checkbox, these frames will also be initialized with the origin pixels. Needless to say, this will destroy any frames that were already there.

## Pixel Operations
Pixel Operations support alternate frames and can be used to affect them.

<img width="287" height="406" alt="PixelOperations" src="https://github.com/user-attachments/assets/2914458e-d9d5-403b-974c-5e8c4b72f06f" />

There is a new section, where you can set if alternate frames are affected. You can also set it so the base sprites are not affected, this gives you the possibility to recolor only the alternate frames.  
Pixel operations affect **ALL** Alternate frames, not just the ones that are enabled. You can further tighten the affected frames with the already existing controls or you can just remove the Alternate frame-group from the list in main window.
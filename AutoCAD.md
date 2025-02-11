# Basics
* Right-click object and open properties to edit `text height` and `colour`.
* Right-click object and `edit block` to edit `text height` and `colour` of objects within a block.
* Hold `SHIFT` and left-click object to unselect.

# Printing to PDF
> ![printing in autocad](https://github.com/user-attachments/assets/6256b5b3-3206-488d-a87a-c4f0f07e6392)

## Not printing monochrome? Colours still showing on PDF?

The colours used in your drawing are possibly not index colours (e.g. color 4). 

**SOLUTION:**

> Use `LAYER` or `QSELECT` to change the colours. Avoid individually editing the blocks (with `Edit Block`) when changing colours by setting the block colour to its respective layer colour with `SETBYLAYER` command (then click `Enter` key twice).

## Lineweight not matching the `Model` layout?

The default lineweight is probably set to 0.25mm.

**SOLUTION:**
>
> Home > Properties > thickness/lineweight dropdown menu > Lineweight settings
>
> Then set the default to desired lineweight (e.g. 0.0mm).
>
> ![image](https://github.com/user-attachments/assets/d52ede82-b7d7-4455-a704-b0187b45dcb4)

# Lines

## Extending Dashes for Dashed Lines

> Home > Properties > Linetype dropdown menu > Other > Show details > Global scale factor
>
> ![image](https://github.com/user-attachments/assets/5b676143-f00f-43fc-8bde-a5ca2a9a0093)

or

> Use the `LTS (LTSCALE)` command (linetype scale).
> See video:
> [https://www.youtube.com/watch?v=fl1AmbMGGh4](https://www.youtube.com/watch?v=fl1AmbMGGh4)

# Mouse

## Snapmode
> Toggle `Snap mode` to turn ON/OFF the cursor jumping from grid point to grid point when drawing.
>
> ![image](https://github.com/user-attachments/assets/9e45e6cf-aa6f-4ae7-89df-45a6263e904a)

## Object Snap
> Toggle `Object Snap` to turn ON/OFF objects from snapping to green square when placing.
>
> ![image](https://github.com/user-attachments/assets/c4257a3f-4b04-43b4-bc01-84a68d4fc206)

## Zoom
> Set zooming factor with `ZOOMFACTOR` command (default is 60).

## Copy/paste objects at different coordinates
> 1. Use the command "Copy with base point"(CTRL+Shift+C);
> 2. Input the coordinates (0,0,0) for the base point or click.
> 3. Paste from clipboard (CTRL+V).
> 4. Input the coordinates (0,0,0).
>
> For more details see: [How to copy / paste objects are in different position, at different coordinates in AutoCAD Products](https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/Copy-Paste-objects-are-in-different-position-at-different-coordinates-in-Advance-Steel.html#:~:text=When%20use%20Copy%20to%20clipboard,(CTRL%2BV)%20command.)

# Revision Clouds
> Annotate > Markup > Revision Cloud > Rectangle
>
> Adjust the arc length of the revision cloud:
>
> ![image](https://github.com/user-attachments/assets/37316cab-dbfd-4909-83ea-a5fbd56d8752)

# Commands

| Command         | Usage                                                                              | References |
| --------------- | ---------------------------------------------------------------------------------- |------ |
| `DGNIMPORT`     | Create a DWG file and enter command to convert DNG to DWG                          | |
| `QSELECT`       | To select all objects that meet a condition (e.g. all objects that are colour Cyan)| |
| `LAYER`         | To edit layers                                                                     | [https://help.autodesk.com/view/ACD/2021/ENU/?guid=GUID-B297EBD9-D68C-47E1-87CE-1B3798496599](https://help.autodesk.com/view/ACD/2021/ENU/?guid=GUID-B297EBD9-D68C-47E1-87CE-1B3798496599)|
| `SETBYLAYER`    | To set colour, lineweight, etc. of block/object to layer colour                                      | |
| `LTS (LTSCALE)` | To change scale of linetype | [https://www.youtube.com/watch?v=fl1AmbMGGh4](https://www.youtube.com/watch?v=fl1AmbMGGh4) |
| `ZOOMFACTOR`    | Set zooming factor          ||

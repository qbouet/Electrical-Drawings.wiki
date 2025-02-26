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

## Window Selection Type
> Use `PICKAUTO` command and type "1" for box selection.
>
> ![image](https://github.com/user-attachments/assets/5114dd32-29f4-4d01-8a74-589ec7c51043)

> Use `PICKAUTO` command and type "4" for lasso selection.
>
> ![image](https://github.com/user-attachments/assets/a561236d-9db7-49da-b3d2-ad3a68ddedc1)


## Snapmode
> Toggle `Snap mode` to turn ON/OFF the cursor jumping from grid point to grid point when drawing.
>
> ![image](https://github.com/user-attachments/assets/421964e2-04ee-4447-8d21-4527dc3e477a)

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

## Paper & Model Space
> Double-click anywhere in viewport to toggle between `PAPER` and `MODEL` space.
> This will allow objects from the `PAPER` space (or the `MODEL` space) to be selected.
> Alternatively, click the toggle as shown below:
>
> ![image](https://github.com/user-attachments/assets/0dc09adc-8d42-44dc-a8c1-2f910ee06608)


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
| `PICKAUTO`      | Set window selection type (e.g. box, lasso) ||

## Redistricting tools

The plugin will expose two map tools for performing redistricting operations. Both tools will be available through the floating redistricting toolbar:

![Toolbar icons for redistricting tools](https://raw.githubusercontent.com/nyalldawson/qgis-redistricting-plugin/ui_design/documentation/ui_design/images/tools.png)

### Interactive Redistricting Tool:

On activation, cursor starts snapping to current district boundaries.
Cursor will only snap to boundaries where there is multiple districts (so e.g. coastal boundaries are not clickable)

Also can click on meshblock itself? (Depends -- we'd have to check if meshblock is an 'edge' of a district -- may be too expensive to check interactively)

When clicked, an overlay appears showing the current (offline) populations of the districts, for each district type.

As the mouse is moved over adjoining meshblocks, these are temporarily re-assigned to one of the clicked boundary districts (work out which district we are assigning to by checking which one 'flips' the meshblock the mouse has just moved over). The overlay with (offline) population counts is immediately updated, showing the new estimated populations of the districts.

A left-click will 'accept' this change (into the layer edit buffer). A right click or 'escape' will cancel the change.

### Redistrict Selected Meshblocks

- Only available when a selection is made in meshblock layer
- 



** We only re-dissolve newly changed meshblocks!!


## Redistricting tools

The plugin will expose two map tools for performing redistricting operations. Both tools will be available through the floating redistricting toolbar:

![Toolbar icons for redistricting tools](https://raw.githubusercontent.com/nyalldawson/qgis-redistricting-plugin/ui_design/documentation/ui_design/images/tools.png)

### Interactive Redistricting Tool:

The Interactive Redistricting Tool allows for instant feedback about the changes in population totals which will result from a potential redistricting operation. It is a live tool and requires no existing selection within a layer to operate. It is designed to allow possible redistricting operations to be tested before "locking in" these changes.

Clicking the Interactive Redistricting Tool button will show a menu asking whether the tool should be modifying the General or Maori Electorates for the meshblocks.

![Menu for Interactive Redistricting Tool](https://raw.githubusercontent.com/nyalldawson/qgis-redistricting-plugin/ui_design/documentation/ui_design/images/interactive_menu.png)

When the tool is activated, the mouse cursor will change to a snapping tool, which snaps to current district boundaries for the selected electorate type. The cursor will only snap to boundaries between multiple electorates (so single electorate boundaries, for example coastal boundaries, are not clickable).

![Cursor snaps to current electorate boundaries](https://raw.githubusercontent.com/nyalldawson/qgis-redistricting-plugin/8c8468b6d73eafeb2f5e5d7b563067636e368b1c/documentation/ui_design/images/snapping.png)

When activated, the tool can be used to either click on one of these current electorate boundaries, or within the area defined by a current electorate itself:

![Clickable regions](https://raw.githubusercontent.com/nyalldawson/qgis-redistricting-plugin/8c8468b6d73eafeb2f5e5d7b563067636e368b1c/documentation/ui_design/images/clickable.png)

When a electorate or electorate boundary is clicked, an overlay appears over the map which displays the current population of the electorates. For performance, these population totals will be based off the estimated offline populations and will not trigger a population request from the Statistics NZ API. 

![Estimated count overlay](https://raw.githubusercontent.com/nyalldawson/qgis-redistricting-plugin/8c8468b6d73eafeb2f5e5d7b563067636e368b1c/documentation/ui_design/images/estimated_count_overlay.png)

As the mouse is moved over adjoining meshblocks, these meshblocks are temporarily re-assigned to a new meshblock. The logic used to assign the new meshblock is:

- If the operation was triggered by clicking a single district, then the meshblocks will be assigned to the clicked district:

![Initial click inside district](https://raw.githubusercontent.com/nyalldawson/qgis-redistricting-plugin/8c8468b6d73eafeb2f5e5d7b563067636e368b1c/documentation/ui_design/images/over_district.png)

- If the operation was triggered by clicking a border between two districts, then the meshblocks will be assigned based on the direction of the cursor movement:

![Moving cursor up](https://raw.githubusercontent.com/nyalldawson/qgis-redistricting-plugin/8c8468b6d73eafeb2f5e5d7b563067636e368b1c/documentation/ui_design/images/district_border1.png)

![Moving cursor down](https://raw.githubusercontent.com/nyalldawson/qgis-redistricting-plugin/8c8468b6d73eafeb2f5e5d7b563067636e368b1c/documentation/ui_design/images/district_border2.png)

As the cursor is moved over meshblocks and they are temporarily re-assigned, the map overlay with estimated population counts is immediately updated, showing the new estimated populations of the affected districts.

The tool operates in the standard "click-click" mode utilised by map tools within QGIS 3.0, where the first left mouse click starts the editing operation for the tool, and a second left-mouse click is required to "lock in" the changes. Clicking the right mouse button, or pressing the ESC key, cancels the operation without making any changes. A left-click will 'accept' this change (pushing the new district assignments into the layer edit buffer).

### Redistrict Selected Meshblocks

- Only available when a selection is made in meshblock layer
- 



** We only re-dissolve newly changed meshblocks!!


# FilterMan

FilterMan solves the problem of finding, reviewing, and bulk-editing elements in large Revit models - without clicking through menus or building complex filters one by one. It is for architects, engineers, and BIM coordinators who need precise control over what they see and what they change.

---

## What it does

FilterMan opens a floating panel where you browse every model element organized by category, family, and type. You search by name or parameter value, check the elements you want, and act on them - isolate, hide, color-code, or zoom in on them in 3D. You can export the checked elements to Excel, edit parameter values there, and send the changes back to Revit in one click. Your selection can be saved to a file and reloaded in the next session.

---

## Requirements

- Revit 2022 or newer
- pyRevit must be installed
- No other software required

---

## Installation

1. Copy the `FilterMan.pushbutton` folder into the `Hackathon.panel` folder inside your pyRevit extension.
2. Open Revit and go to the pyRevit tab.
3. Click **Reload** to refresh the ribbon.
4. The FilterMan button will appear in the Hackathon panel.

---

## How to open FilterMan

Find the **FilterMan** button in the **Hackathon** panel of the **Bimplan-WIP** ribbon tab. Click it once. A splash screen appears briefly while FilterMan scans the model - this takes a few seconds on large projects. The main window then opens. Click the button again to bring the window to the front if it is behind other windows.

---

## Main Panel - quick start

### Searching

Type any text in the search bar at the top. FilterMan instantly narrows the tree to matching elements. Use the four checkboxes below the search bar to control what is searched:

- **Family** - matches the family name (e.g. "Basic Wall", "Door - Single").
- **Type** - matches the type name (e.g. "200mm Concrete", "0915 x 2134mm").
- **Param Name** - matches the name of any parameter on the element.
- **Param Value** - matches the value stored in any parameter.

You can combine any of them.

💡 Type `concrete` to find all families that have "concrete" anywhere in their name, type, or parameter values.

### The tree

The tree organizes elements in four levels:

- **Category** - the Revit category, such as Walls, Doors, or Structural Columns.
- **Family** - the family used, such as "Basic Wall" or "M_Door-Single-Flush".
- **Type** - the specific size or variant within that family.
- **Instance** - each individual placed element, shown with its Mark and level.

Click the arrow next to any row to expand it. Click again to collapse. Use **Expand All** and **Collapse All** to open or close the entire tree at once.

Checking a category checks every family, type, and instance inside it. Checking a type checks all its instances. You can uncheck individual instances after checking a parent.

Enable **Active View** (top-right of the panel) to limit the tree to elements visible in your current Revit view only.

### Selecting elements

There are two separate concepts: *checking* in FilterMan and *selecting* in Revit.

- **Checking** (the checkbox in the tree) marks elements in FilterMan for batch actions. The count at the bottom shows how many are checked.
- **Selecting** (blue highlight in Revit) is Revit's own selection, used for editing or inspecting properties.

**Select in Revit** - takes everything you have checked in FilterMan and highlights it in Revit. Use this when you want to inspect properties or run Revit commands on your FilterMan selection.

**Check from Revit** - takes whatever is currently highlighted in Revit and checks those same elements in FilterMan. Use this to bring an existing Revit selection into FilterMan for further action.

Use **Select All** to check every element in the tree at once. Use **Deselect All** to clear all checks. The **Checked Only** button hides all unchecked elements so you can review exactly what you have selected.

### View actions

These buttons act on all checked elements in the current view:

- **Isolate** - hides everything else in the view, leaving only the checked elements visible.
- **Temp. Hide** - hides the checked elements and keeps everything else visible.
- **Color** - applies a color override to the checked elements. A color picker appears.
- **Selection Box** - draws a tight 3D bounding box around the checked elements and switches to the 3D view.
- **Reset All** - removes all temporary overrides - isolate, hide, color, and selection box.

⚠️ Isolate, Temp. Hide, and Color are temporary view overrides. They do not change the model. **Reset All** undoes all of them.

### Saving and loading selections

**Save Checked - JSON** saves a record of which elements you have checked. Choose a file name and location. The file stores element IDs, not the elements themselves - if elements are deleted from the model, those IDs will no longer match anything.

**Load JSON** reopens a previously saved selection file and restores the same checks in the tree.

💡 If you select 200 specific structural columns for a clash check, save the selection so you can reload it in the next session without searching again.

---

## Advanced Panel - Filter Table & Excel

The Advanced panel lets you review element data in a table, apply precise filter conditions, and exchange parameter values with Excel. Open it when you need to audit parameters, find elements with missing data, or batch-update values across many elements.

### Opening the Advanced panel

Click **Advanced - Filter Table & Excel** at the bottom of the main panel. The panel slides out to the right.

### Filtering the table

Choose a scope first:

- **Checked items** - the table shows only the elements you have checked in the tree. This is the default.
- **All elements** - the table shows up to 2000 elements from the model.

To add a filter condition, use the dropdowns below the scope buttons. Select a field (Family Name, Type Name, Category, Level, or a specific parameter), choose an operator (contains, equals, begins with, and so on), type a value, and click **Apply**.

💡 To find all walls with "concrete" in the type name: set Field = Type Name, Operator = contains, Value = concrete, then click Apply.

You can add multiple conditions. All conditions must match for an element to appear (AND logic). Click **Clear Filters** to remove all conditions and show everything again.

### Adding columns

By default the table shows Family Name and Type Name. Click **+ Add Column** to add any Revit parameter as a column. This lets you see, for example, the Mark, Level, or Fire Rating of every element at a glance.

### Exporting to Excel

Click **Export Excel** to save the current table as an Excel file. The file contains one row per element with the ID, Family Name, Type Name, and any additional columns you added.

### Importing from Excel

After editing values in Excel, click **Import Excel** to load the file back. FilterMan shows a preview - green cells will be updated, red cells cannot be changed (the parameter is read-only or does not exist on that element type). Click **Overwrite Data** to apply the changes to the model, or **Cancel Preview** to discard them.

⚠️ Important:
Only parameter values are updated.
You cannot change which family an element belongs to by editing the Family Name column - that column is for reference only.
The ID column must never be changed - it is how FilterMan identifies each element.

---

## Practical examples

**1. Isolating all interior doors on Level 1**

1. Type `door` in the search bar to narrow the tree to the Doors category.
2. Open the Advanced panel and set Scope to **Checked items**.
3. Add condition: Level equals `Level 1`, then click **Apply**.
4. Click **Select All** in the main panel to check every matching door.
5. Click **Isolate** - Revit hides everything except those doors.

**2. Finding walls with a missing Mark and filling it in via Excel**

1. Expand the Walls category in the tree and check all wall instances.
2. Open the Advanced panel, add column **Mark** via + Add Column.
3. Add condition: Mark has no value, then click **Apply**.
4. The table now shows only walls where Mark is empty.
5. Click **Export Excel**, fill in the Mark values in Excel, click **Import Excel**, review the preview, then click **Overwrite Data**.

**3. Zooming into a group of structural columns in 3D**

1. Search for `structural columns` in the tree.
2. Check the columns you are interested in (or click Select All).
3. Click **Selection Box**.
4. Revit switches to the 3D view and frames exactly those columns with a section box.

**4. Saving a multi-category selection and reloading it next session**

1. Check elements across several categories - for example, specific walls, doors, and windows for a room study.
2. Click **Save Checked - JSON** and save the file to a shared folder.
3. Close Revit. In the next session, open FilterMan and click **Load JSON**.
4. Select the same file - the same elements are checked again immediately.

---

## Tips

- Use **Active View** to limit the tree to what is visible on screen - speeds up loading in large models.
- Use **Checked Only** after selecting to confirm exactly which elements are included before running a view action.
- The **Color** button is useful for visual QA - color one group red and another green to compare categories in a single view.
- Save your selection before running **Isolate** - you can reload it if you accidentally lose the checked state.
- If the Advanced panel table is slow to load, switch scope from **All elements** to **Checked items** and check only what you need first.

---

## Troubleshooting

**Selection Box does nothing** - FilterMan needs at least one orthographic 3D view in the model. Create a default 3D view (View > 3D View) and try again.

**The tree is empty** - If **Active View** is enabled, the current view may contain no model elements (for example, a schedule or a sheet). Switch to a floor plan or 3D view and click **Refresh**.

**Import Excel - all cells are red after preview** - Red cells mean those parameters are read-only for those elements. This happens when elements belong to a Revit Group or when the parameter does not apply to that category. The result message after clicking Overwrite Data shows exactly how many values were updated and how many were skipped.

**FilterMan opens a second window** - This should not happen in normal use. If it does, close both windows and click the ribbon button once.

---

## Version

2.0

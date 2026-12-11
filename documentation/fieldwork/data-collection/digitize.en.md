---
title: Digitize and edit
tx_slug: documentation_fieldwork_digitize
---

# Digitize and Edit

QField allows you to digitize, edit, and delete point, line, and polygon features along with their attributes in the field.
To modify only existing attribute values, stay in **Browse Mode** :material-map:.
To add new features or modify existing geometries, switch to **Digitize Mode** :material-pencil:.

When switching to :material-pencil:, a **Digitizing information bar** appears at the bottom of the map canvas:

- The **Active Layer Combobox** displays the active layer where your newly digitized features will be saved.
Tap on the combobox to quickly switch to a different editable layer without opening the **Side Dashboard** (:material-menu:).

!![](../../assets/images/digitizing_layer_information_overlay.png)

!!! Workflow
    1. Open the **Side Dashboard** (:material-menu:) and tap (<span style="color:green">:material-pen:</span>) to switch to **Digitize Mode**.
    2. Check that the **Digitizing information bar** displays the layer you want to add features to.
    3. (Optional) Tap the combobox in the information bar to switch to another editable layer before digitizing.

## Adding New Objects

### Adding Point Objects

!!! Workflow
    1. Move the :material-crosshairs-gps: to the target location where you want to add the point.
    2. Tap <span style="color:green">:material-plus-circle:</span> in the lower-right corner to create the point feature.
        (Optional) Enable **Lock to position** in the GNSS menu to snap the crosshair directly to your current GNSS location.

        !![](../../assets/images/lock_to_position_icon.png,200px)

    3. (Optional) Tap the red <span style="color:red">**X**</span> to cancel creating the feature.

### Adding Line or Polygon Objects

!!! Workflow
    1. Move the :material-crosshairs-gps: to the starting position of the line or polygon.
    2. Tap <span style="color:green">**:material-plus-circle:**</span> in the lower-right corner to place the first vertex.
    3. Pan the :material-crosshairs-gps: to each subsequent vertex position and tap <span style="color:green">**:material-plus-circle:**</span> to add vertices.
    4. (Optional) Tap <span style="color:red">**:material-minus:**</span> to undo the last added vertex.
    5. Tap <span style="color:green">**:material-check:**</span> to finish digitizing the geometry (requires at least 2 vertices for lines and 3 vertices for polygons).
    6. (Optional) Tap the red <span style="color:red">**X**</span> to cancel creating the feature.

    ![type:video](../../assets/videos/collect_features.mp4)

### Additional Editing Settings

You can configure hardware and touch shortcuts to speed up your field data collection:

- **Use volume keys to digitize:** Use physical device volume buttons to add and remove vertices without tapping the screen *(Android only)*.
- **Allow finger tap on canvas to add vertices:** Tap directly anywhere on the map canvas to place vertices instead of using the crosshair button.

!!! Workflow
    1. Open the **Side Dashboard** (:material-menu:).
    2. Tap on :material-dots-vertical: at the top right and select *Settings > General*.
    3. Toggle **Use volume keys to digitize** or **Allow finger tap on canvas to add vertices**.

    !![](../../assets/images/activate-digitize-with-volumen-keys.png,500px)

### Attribute Form

After finishing a geometry, the attribute form opens and you can populate the prepared forms.

See [here](../../how-to/project-setup/attributes-form.md) how to configure your attribute forms.

#### Add Values Using QR Codes and Barcodes

!!! Workflow
    1. Open the feature attribute form.
    2. Tap on :material-dots-vertical: next to the target attribute field.
    3. Choose from the available field actions:
        - **Copy**
        - **Paste**
        - **Scan Code:** Reads QR codes, barcodes, and NFC text tags.

        !![](../../assets/images/digitizing-with-qr-code-1-attribute-form.png)

    4. Tap **Scan Code**.

        !![](../../assets/images/digitizing-with-qr-code-2-selecting-scan-code.png)

    5. Scan the code or NFC tag and tap :material-check: to insert the value into the field.

        !![](../../assets/images/digitizing-with-qr-code-3-code-reader.png)
        !![](../../assets/images/digitizing-with-qr-code-4-it-worked.png)

!!! Note
    Both the camera code scanner and NFC tag detector are enabled by default when opening the Code Reader.
    You can disable either of these features inside the reader dialog to conserve device battery.

#### Remember Attribute Values

To reuse attribute values across consecutive new features, tap the pin icon (<span style="color:green">:material-pin:</span>) next to any field so QField remembers the last entered value.

![type:video](../../assets/videos/remember_checkboxes.mp4)

!!! Note
    Remembered attribute values apply only when **adding** new features.

## Editing Existing Geometries

!!! Workflow
    1. Switch to **Digitize Mode** by opening the **Side Dashboard** :material-menu: and tapping <span style="color:green">:material-pen:</span>.
    2. Tap the existing feature on the map canvas to identify it.
    3. Open the feature form and tap on :material-vector-polyline-edit:.
    4. Select a geometry editing tool by clicking on :material-dots-horizontal:
        - **Vertex Editor Tool (:material-vector-point=select:):** Move, add, or delete individual vertices on existing geometries.
        - **Split Tool (:material-content-cut:):** Split a line or polygon feature into two separate features inheriting the original attributes.
        - **Reshape Tool (:material-arrange-bring-forward:):** Modify line or polygon boundaries by drawing a reshaping line across or along the feature.
        - **Eraser Tool (:material-eraser:):** Erase parts of a polygon or carve holes inside an existing geometry.
        - **Ring Tool :** Create an interior ring (donut hole) inside a polygon, with an option to fill the hole with a new polygon feature.

### Editor Tool

![type:video](../../assets/videos/edit-tool.webm)

### Reshape Tool

![type:video](../../assets/videos/reshape-tool.webm)

### Split Tool

![type:video](../../assets/videos/split-tool.webm)

### Eraser Tool

![type:video](../../assets/videos/erase-reshape-tool.mp4)

### Ring Tool

![type:video](../../assets/videos/ring-tool.webm)

## Merging Features

Combine multiple selected features on the same layer into a single merged geometry.

!!! Workflow
    1. Tap a feature on the map canvas to identify it.
    2. Long-press the feature in the identification list to enter multi-selection mode.
    3. Tap additional features to add them to your selection.
    4. Tap on :material-dots-vertical: in the top-right corner and select **Merge Selected Features**.

    !![Multi-Select](../../assets/images/multi-select-actions.png)

## Freehand Digitizing

When using a stylus or mouse on line or polygon layers, QField supports freehand drawing to create or reshape geometries smoothly.

!!! Workflow

    1. Switch to **Digitizing Mode** <span style="color:green">:material-pen:</span>.
    2. Enable the free-hand mode by tapping on :material-draw:.
    ![type:video](../../assets/videos/freehand-digitizing.mp4)<!-- markdown-link-check-disable-line -->

## Snapping

Enable snapping (:material-magnet:)  in **Digitize Mode** to align new vertices precisely to existing feature vertices or segments.

!!! Workflow
    1. Switch to **Digitize Mode** <span style="color:green">:material-pen:</span> to reveal the expandable digitizing options button (:material-pen: + :material-cog:) in the top-left corner below the **Side Dashboard** button.
    2. Toggle the snapping icon (:material-magnet:) before placing your first vertex or editing a geometry.

    !![Snapping](../../assets/images/snapping.png)

!!! Note
    Snapping tolerances and target layers follow the snapping configuration defined in your QGIS project.
    Read more in the [Project Snapping Documentation](../../how-to/data-collection/digitize.md#snapping).

## Snap to Common Angle

Constrain line and polygon segments to predefined angles while digitizing.

!!! Workflow
    1. Switch to **Digitize Mode** <span style="color:green">:material-pen:</span> and start adding a line or polygon feature (:material-plus-circle:).
    2. Tap on (:material-pen: + :material-cog:) at the top-left corner and long-press the :material-angle-acute:.
    3. Select a predefined angle (`10°`, `15°`, `30°`, `45°`, or `90°`) and tap it to activate angle snapping.
    QField maintains the angle lock relative to the previous segment across subsequent vertices.

    ![type:video](../../assets/videos/snap-to-common-angles.mp4)

## Topological Editing

When topological editing is enabled in your QGIS project, moving shared vertices or boundaries automatically updates adjacent connected features to prevent gaps and overlaps.

![type:video](../../assets/videos/edit_topo.webm)

The specific topological editing rules must be set in the [QGIS project](../../how-to/data-collection/digitize.md#topological-editing).

## Editing Multiple Attributes

Update attribute values across multiple features simultaneously.

!!! Workflow
    1. Identify features on the map canvas and long-press an entry to enter multi-selection mode.
    2. Select all additional features you want to update.
    3. Open the multi-edit attribute form, modify the desired fields, and tap :material-check: to apply changes to all selected features.

    ![type:video](../../assets/videos/multi_editor.webm)

## Copy, Cut, and Paste

Copy or cut features and paste them into the same layer or a different target layer regardless of geometry type.
QField automatically maps values between fields with matching attribute names while leaving unmatched fields blank.

![type:video](../../assets/videos/copy_paste.webm)

## Delete Features

!!! Workflow
    1. Select one or more features by opening a feature attribute form or using multi-selection in the identification list.
    2. Tap the three-dotted menu *(⋮)*.
    3. Select **Delete feature(s)** and confirm deletion.

    !![](../../assets/images/delete-single-feature.png)
    !![](../../assets/images/delete-multiple-features.png)

## Geofencing

QField includes a built-in geofencing that monitors your live GNSS position against selected polygon boundaries (including user- or attribute-filtered zones) configured via QFieldSync in QGIS.
![type:video](../../assets/videos/geofencing-alert.webm)

If the project is configured with **Prevent digitizing when alerting**, QField automatically hides the digitizing toolbar while an alert is active to prevent accidental data collection in prohibited areas.
Refer to the [Geofencing Setup Guide](../../how-to/navigation-and-positioning/geofencing.md) to configure geofencing rules in QGIS.

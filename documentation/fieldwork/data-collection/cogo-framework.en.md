---
title: COGO framework - coordinate geometry
tx_slug: documentation_fieldwork_cogo-framework
---

# COGO framework - coordinate geometry

The Coordinate Geometry (COGO) framework defines spatial feature locations using mathematical functions and precise measurements.
By entering coordinates, bearings, or distances, QField calculates accurate vertex and feature positions without requiring physical presence at the target location.

!!! Note
    QField renders dynamic visual guides (lines, circles, and point previews) on the map canvas in real time as you enter parameters, allowing you to verify inputs before creating features.

## Example use case

_Mapping a property boundary where physical access is obstructed (for instance, by dense vegetation or fence lines).
COGO tools allow digitizing boundary corners by measuring offsets from accessible locations._

## Enabling COGO in QField

COGO operations are available in digitize mode.

!!! Workflow
    1. Enter your project in QField.
    2. Open the **Side Dashboard** (:material-menu:) and enable digitize mode  by tapping the <span style="color:green">:material-pencil:</span>.
    2. Select the target layer to edit.
    3. Tap on the editing tools :material-pencil: + :material-cog: on the map canvas.
    4. Tap the :material-math-compass: to enable the COGO tools overlay.

Once active, choose from three COGO operations:

- **Point by XY[Z]**
- **Point at intersection of two circles**
- **Point by distance/angle [to another point]**

## COGO operations

### Point by XY[Z]

Construct points using exact coordinate values.
This is useful when entering precise coordinates received from external surveys or spatial data sources.

!!! Workflow
    1. Tap the **XY** icon on the COGO tools overlay.
    2. Select a coordinate source method:
        - Select a feature location using :material-format-list-bulleted:.
        - Use the map location <span style="color:lightblue">:material-target-account:</span>
        - Use your current GNSS location (positioning must be active) <span style="color:lightblue">:material-crosshairs-gps:</span>.
        **Note:** If the target layer supports 3D geometries, enter an **Elevation** value.
    3. Confirm coordinate values.
    A green preview vertex displays on the map canvas.
    4. Tap the <span style="color:lightgreen"> :material-plus-circle:</span> to save the new feature.
    ![XY option](../../assets/images/cogo-xy-option.png)

### Point at intersection of two circles

Construct points at the intersection of two circle radii drawn from reference origin points.
This is useful when digitizing unreachable features (such as measuring offsets from two known survey points).

!!! Workflow
    1. Tap on :material-circle-multiple-outline: on the COGO tools overlay.
    2. Set origin center points and radii for two circles using :material-format-list-bulleted:, :material-target-account:, or :material-crosshairs-gps: options.
    3. Select preferred intersection point **A** or **B** displayed on the map canvas.
    4. Tap the <span style="color:lightgreen"> :material-plus-circle:</span> to save the feature at the selected intersection point.
    !![](../../assets/images/cogo-two-circle-option.png,250px)

### Point by distance/angle [to another point]

Construct points using distance offsets and bearing angles from an origin point.
This is useful for utility and cadastral surveys measuring precise property boundaries or pipeline offsets.

!!! Workflow
    1. Tap on :material-angle-acutre: on the COGO tools overlay.
    2. Set an origin point using :material-format-list-bulleted:, :material-target-account:, or :material-crosshairs-gps: options.
    3. Enter distance and bearing relative to North.
    **Note:** If the target layer supports 3D geometries, enter an **Elevation** offset value.
    4. Inspect the virtual dashed line and green preview point connecting the origin to the target location.
    5. Tap the <span style="color:lightgreen"> :material-plus-circle:</span> to save the feature.
    !![Add a feature by a distance and a bearing](../../assets/images/cogo-distance-beaering-option.png,250px)

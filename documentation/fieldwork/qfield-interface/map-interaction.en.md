---
title: Interact with the map
tx_slug: documentation_fieldwork_map-interaction
---

# Interact with the map

There is a lot you can do inside QField.
There exists a number of buttons, icons and settings, which may or may not be relevant for your use case.

## Modes

It is important to understand that there are two **modes** in which you can work

- The **Browse mode** (:material-map:) and
- The **Digitize Mode** (:material-pencil:)

### Browse mode

As the name suggests, while being in browse mode, you can view and select features within all identifiable layers in the project.
It is also possible to edit attributes of existing features, by clicking on a feature of interest and opening its attribute table.

!![Browse mode identify and edit](../../assets/images/browse_mode_identify_and_edit.png,500px)

### Digitize mode

If you want to actually digitize new objects or modify the geometry of existing ones, you have to switch to **digitize mode**.

!!! Workflow

    1. Open the **Side Dashboard** :material-menu:
    2. At the bottom right of the legend, tap on the **:material-pencil:**  to start editing.
    3. On the bottom right of the map canvas, a <span style="color:green">**:material-plus:**</span> will indicate that you can add new features.
    You will add new features to the layer that is highlighted in green of your legend.
    !![](../../assets/images/activate-edit-mode.png)

!!! Note

    - You can only edit a feature's geometry if you are in **Digitize Mode**
    - QField ensures that when you digitize that your added points, lines or polygons will not have duplicate vertices.

## Map legend

!!! Workflow

    1. Open the :material-menu: and expand the layers list to display the legend of the map.
    2. Long-press or double-tap on a layer
    !![](../../assets/images/howto_legendoptions.png)

        - **Reload icon** to get the current data of a layer with remote sources.
        - **Show on map** to control visibility.
        - **Show labels** to control the visibility of the labels.
        - **Opacity Slider** (:material-opacity:) to control the transparency of the layer.
        - **Zoom to layer** :material-arrow-expand-all: to have all the layer items on the map.
        - **Show feature list** (:material-format-list-bulleted:) to show all the layer's features in the identification list.
        - **Setup tracking** (:matieral-walk:) to set up tracking mode of layer.

## Map themes

!!! Workflow
    1. Open the :material-menu:.
    2. If *Map themes* have been set in your QGIS project, a **Dropdown** will automatically appear where you can choose the active theme.
    ![type:video](../../assets/videos/theme.webm)

## Select features

If you want to select an existing feature you can do this in several ways but the easiest is while being in **Browse mode** (:material-map:).

!!! Workflow

    1. Tap on a feature on the map to identify it.
    If several features are located where you tapped (either because there are multiple features really close one to another, or because several layers are overlapping), they will all be listed in the menu that opens on the right of the screen.
    !![](../../assets/images/howto_identification.png)
    2. Tap on one of the listed features to select the feature and open its attributes.
    3. Once selected you can do several things:
        1. Tap on the :material-arrow-left: :material-arrow-right: to switch between all the identified features.
        2. Tap on the **Edit Button** (A with the pen) to edit the attributes of the selected feature.
        3. Tap on the :material-dots=vertical: from where you can:
            - **Zoom to the Feature** (:material-arrow-collapse-all:)
            - **Enable Auto-Zoom** (:material-square-outline:) to the selected feature
            - **Process** (:material-hammer-screwdriver:) the feature further.
            - **Move** (:material-arrow-expand-all:) the feature.
            - **Duplicate** (:octicons-duplicate-24:) the feature.
            - **Rotate** (:material-rotate-3d-variant:) the feature.
            - **Update Attributes from feature** (:material-arrow-down-right-bold:) - this allows you to copy the attributes from another feature, which you have to select.
            - **Delete** (:material-trash-can:) the feature
            !![](../../assets/images/howto_featureinfo.png)

### Multi-select features

Sometimes you may want to multi-select several features at once to merge them or edit their attributes at the same time.

!!! Workflow

    1. Switch to **Browse Mode**
    2. Tap on one or more features at once and long-press on the features you want to select.
    !![Multi-selected polygons](../../assets/images/multi-select.png)
    3. Tap on the :material-dots-vertical: on the top right of the feature list.
    4. From there you can select between multiple options:
        - **Toggle Feature Selection**
        - **Print Atlas Feature(s) to PDFs (:material-printer-outline:)**: You can print a PDF of your selected features either with the in-built default template or with a pre-defined one which was built by your Project Manager.
        - **Merge (:material-merge:)** your selected features
        - **Move** (:material-arrow-expand-all:) your selected features
        - **Duplicate (:octicons-duplicate-24:)** your selected features
        - **Delete** (:material-trash-can:) your selected features
        - Further **Process** (:material-hammer-screwdriver:) your selected features: You can read more about the different processing operations [here](../data-collection/processing.md)
        !![Multi-selected actions](../../assets/images/multi-select-actions.png)

## Scale bar

!!! Workflow

    1. Open your project in QField.
    2. Open the **Side Dashboard** (:material-menu:).
    3. Tap on the :material-dots-vertical and open **Settings**.
    4. Under the **General** tab enable **Show scale bar**.
    !![](../../assets/images/scale_bar_toggle.png,900px)

## 3D map view interactions

QField supports viewing and interacting with your project data in a 3D map view.
By utilizing elevation data (either an automatic online DEM or a custom DEM configured in your QGIS project),
your map layers are draped as textures over the 3D surface.
You can interactively navigate your map in 3D and seamlessly synchronize extents with the 2D canvas.

[**Learn more about configuring and using the 3D Map View.**](../qfield-interface/3d-map-view.md)

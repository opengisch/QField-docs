---
title: Bookmarks
tx_slug: documentation_how-to_bookmarks
---

# Bookmarks

QField allows you to save, organize, and navigate to spatial bookmarks across sessions and projects.
By default, bookmarks are displayed as marker overlays on the map, searchable via the search menu, and accessible from a dedicated list panel.

## Bookmark types

QField can handle two distinct types of spatial bookmarks:

* **User Bookmarks:** You can create bookmarks directly inside QField.
You can access, edit, export and group them by colors across all your local projects.
* **Project Bookmarks:** These come with your QGIS project file (`.qgs`/`.qgz`) on the desktop.
These appear under the **Project bookmarks** section header in the list view and are read-only in QField.

## Bookmark interaction

You can either interact with bookmarks directly on the map canvas or through the **Bookmark List**.
If you want to see bookmarks on the map, you will have to enable them under the general settings.

!!! Workflow

    1. Open the **Side Dashboard**.
    2. Tap the **3-dotted menu** icon to open **Settings**.
    3. Under **General**, toggle **Enable Bookmarks**.
    !![](../../assets/images/bookmarks-toggle.png, 800px)

Once enabled you can either **Display** their name by single-tapping on the bookmark or **re-center and zoom** to the map extent of where the bookmark was saved by double-tapping on it.
!![](../../assets/images/bookmarks.png)

### Bookmark list

To see all your saved bookmarks at once you can access the Bookmark List.

!!! Workflow

    1. Open the **Side Dashboard** (:material-menu:).
    2. Tap the :material-dots-vetical: and select **Bookmarks** :material-bookmark: in the menu.
    3. The Bookmark List will open, categorized into color groups (<span style="color:green">**Green**</span>, <span style="color:orange">**Orange**</span>, <span style="color:red">**Red**</span>, <span style="color:blue">**Blue**</span>).
    If there are project bookmarks, which were created in QGIS before, they will be shown in this list
    4. Tap any bookmark in the list to instantly jump to its location on the map.
    !![](../../assets/images/list_panel_bookmarks.png)

## Adding a new bookmark

Bookmark locations capture both the target point coordinates and the active map scale to preserve your preferred zoom level.

!!! Workflow

    Option 1: Long-Press on the Map

    1. Long-press on the map canvas at the desired location.
    2. Tap **Add Bookmark** in the pop-up context menu.
        !![](../../assets/images/bookmarks-add-from-touch.png, 300px)
    3. Enter a custom name and select a color marker group (<span style="color:green">**Green**</span>, <span style="color:orange">**Orange**</span>, <span style="color:red">**Red**</span>, <span style="color:blue">**Blue**</span>).
        !![](../../assets/images/bookmarks-properties.png, 800px)

!!! Workflow

    Option 2: Location Pie Menu

    1. Tap on your current location marker on the map canvas.
    2. Tap the :material-bookmark-plus: in the bottom-right of the pie menu.
    3. Define the name and select a color.
    !![](../../assets/images/pie-menu-bookmark.png, 300px)

## Managing and exporting bookmarks

You can edit, copy and delete your own bookmarks either one-by-one or multiple at the same time.
You can also export them as standalone vector datasets, such as GeoPackages.

### Individual bookmark actions

!!! Workflow

    Under the Bookmark List Panel, tap the :material-dots-vertical: next to the user bookmark in the Bookmark List panel to access quick actions:

    - **Edit Bookmark: (:material-pencil:)** Modify the name or change the color group.
    - **Navigate to bookmark (:material-flag-outline:):** Sets the location as your active navigation destination.
    - **Copy Bookmark Details (:material-content-copy:):** Copies the bookmark name and its geographic coordinates (formatted in map CRS) directly to your clipboard.
    - **Delete Bookmark (:material-trash-can:):** Permanently removes the bookmark.
    !![](../../assets/images/bookmarks_individual_actions.png, 300px)

### Multi-selection and deletion

!!! Workflow

    1. Open the **Bookmarks List**.
    2. Long-press on any user bookmark, or tap the top :material-dots-vertical: and select **Toggle Bookmark Selection**.
    3. Check the boxes next to the bookmarks you wish to select.
    4. Tap the :material-dots-vertical: and select **Delete Selected Bookmark(s)** (:material-trash-can:).
    !![](../../assets/images/delte_multiple_bookmarks.png, 300px)

### Exporting bookmarks

You can export your user bookmarks into a standalone GeoPackage (`.gpkg`) to share with colleagues or archive externally.

!!! Workflow

    Open the **Bookmarks List**.

    **Option 1: Export all Bookmarks**

    2. Tap :material-dots-vertical:
    3. Select **Export All User Bookmarks**.

    **Option 2: To export selected bookmarks**

    2. Long-press on the bookmark(s) you wish to export
    3. Tap on the :material-dots-vertical:
    4. Select **Export Selected Bookmark(s)**.

    In both cases QField will compile the point geometries, names, and color into a `.gpkg` file and prompt you with the **Send to...** dialog to transfer the file via email, cloud drive, or messaging apps.
    !![](../../assets/images/export_multiples_bookmarks_to_gpkg.png, 300px)

## Navigating to a bookmark

You can set any bookmark directly as an active navigation destination.

!!! Workflow

    **Option 1: Via the Bookmark List**

    1. Open the **Side Dashboard** (:material-menu:)
    2. Tap the :material-dots-vertical: and select **Bookmarks (:material-bookmarks:)**.
    2. Tap the :material-dots-vertical: next to the bookmark name.
    3. Select **Navigate to bookmark** (purple navigation flag icon).
    !![](../../assets/images/navigate_to_bookmark.png, 300px)

    **Option 2: Via Search (Locator)**

    1. Tap the **Search Bar** (:material-magnify:) on the map canvas.
    2. Type the bookmark name (or type `b ` to filter explicitly for bookmarks).
    3. In the search results list, tap the <span style="color:purple">:material-flag:</span> next to the bookmark name to immediately start navigating, or tap the text to center the map canvas.
    !![](../../assets/images/bookmarks-search.png, 300px)

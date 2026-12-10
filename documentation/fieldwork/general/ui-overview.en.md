---
title: User interface overview
tx_slug: documentation_fieldwork_qfield_interface_ui_overview
---

# QField User Interface Overview

This page provides a numbered visual reference for the screens, toolbars, buttons, and status icons across the QField mobile interface.

## 1. Welcome Screen and Home Actions
:material-tablet: Fieldwork

The **Welcome Screen** appears when you launch QField (or when you return home via :material-home-outline: from the **Side Dashboard** :material-menu:). From here, you can configure global app preferences, open cloud or local projects, create a new field project from scratch, or jump back into recent work.

!![QField Welcome Screen](../../assets/images/ui-overview-welcome-screen.png,400px)

| # | Icon | UI Element | Description |
| :---: | :---: | :--- | :--- |
| **1** | **:octicons-sliders-24:** | **Settings & Tools Menu** | Opens global [QField Settings](#2-qfield-settings-general-tab) (*General*, *Positioning*, and *Variables*), the **Plugin Manager** (:material-puzzle-outline:), the application **Message Log**, and **About QField**. |
| **2** | <span style="color:blue">:material-cloud:</span> | **QFieldCloud projects** | Opens the [QFieldCloud](../../get-started/tutorials/get-started-qfc.md#from-qfieldcloud-to-qfield) screen to sign in, browse, filter, download, and synchronize cloud-hosted projects. |
| **3** | <span style="color:green">:material-folder-outline:</span> | **Local projects and datasets** | Opens QField's local file browser to access projects and standalone datasets stored on your device, or to [import data](../general/storage.md#2-importing-projects-and-datasets) from folders, `.zip` archives, URLs, or WebDAV servers. |
| **4** | <span style="color:green">:material-plus:</span> | **Create new project** | Launches an in-app wizard to [create a new project](../create-project.md) directly on your device with a basemap, custom notes/track layers, and camera integration. |
| **5** | <span style="color:green">:material-map:</span> / <span style="color:blue">:material-cloud:</span> | **Recent Cloud Project Card** | One-tap shortcut card in **Recently Opened** indicating a locally downloaded **QFieldCloud project** (distinguished by the blue cloud badge overlaid on the map icon). |
| **6** | <span style="color:green">:material-map:</span> | **Recent Local Project Card** | One-tap shortcut card in **Recently Opened** indicating a **local QGIS project** stored on the device (standalone vector/raster datasets display :material-file-outline:). |
| **7** | — | **Load last opened project on launch** | When enabled, QField skips the Welcome Screen on startup and automatically reloads your most recently opened project or dataset. |

---

## 2. QField Settings — General Tab
:material-tablet: Fieldwork

Access **QField Settings** by tapping **:octicons-sliders-24:** on the Welcome Screen (or opening the **Side Dashboard** :material-menu:, tapping :material-dots-vertical:, and selecting **Settings** **:octicons-sliders-24:**). The **General** tab controls map canvas rendering, digitizing shortcuts, UI appearance, network proxy settings, and advanced performance behaviors.

!![QField Settings - General Tab](../../assets/images/ui-overview-settings-general.png,800px)

### Navigation & Settings Tabs

| # | UI Element | Description |
| :---: | :--- | :--- |
| **1** | **Back Button** | Closes **QField Settings** and returns to the active map canvas or **Welcome Screen** (:material-home-outline:). |
| **2** | **Settings Tabs** | Switches between **General** (canvas, editing, UI, network, and advanced preferences), **[Positioning](#3-qfield-settings-positioning-tab)** (GNSS receiver, NTRIP RTK presets, antenna height, and vertical grid shift), and **[Variables](#4-qfield-settings-variables-tab)** (custom global device variables). |

### Map Canvas

| # | Setting | Description |
| :---: | :--- | :--- |
| **3** | **Show scale bar** | Displays a dynamic scale bar on the map canvas (which can also be tapped to jump between predefined map scales when configured in the project). |
| **4** | **Show zoom controls** | Displays on-screen `+` and `-` zoom buttons on the map canvas for single-handed zooming without pinch gestures. |
| **5** | **Show bookmarks** | Renders saved personal and project [spatial bookmarks](../qfield-interface/bookmarks.md) directly on the map canvas. |
| **6** | **Enable map rotation** | Allows rotating the map canvas freely using a two-finger twist gesture (accompanied by an interactive compass rose to reset orientation to North). |
| **7** | **Map canvas rendering quality** | Adjusts map rendering resolution (*Best quality*, *Lower quality*, etc.). Lower quality reduces memory usage and speeds up rendering on lower-powered devices. |

### Digitizing & Editing

| # | Setting | Description |
| :---: | :--- | :--- |
| **8** | **Show digitizing information** | Overlays live numerical coordinates (`X`/`Y` or `Lon`/`Lat`) next to the crosshair (:material-crosshairs:) while adding or editing geometries in **Digitize Mode** (:material-pencil:). *(On Android devices, **Use volume keys to digitize** also appears in this section.)* |
| **9** | **Allow finger tap on canvas to add vertices** | Single-tapping the canvas repositions the crosshair (:material-crosshairs:) to that point, while double-tapping adds a vertex directly without pressing <span style="color:green">:material-plus-circle:</span>. |
| **10** | **Consider mouse as a touchscreen device** | Makes mouse clicks behave like finger touch interactions rather than hovering stylus/cursor behavior (useful when testing mobile touch workflows on desktop). |

### User Interface

| # | Setting | Description |
| :---: | :--- | :--- |
| **11** | **Customize search bar** | Opens configuration options (`...`) to toggle individual [search bar](../qfield-interface/search.md) (:material-magnify:) locators (feature search, spatial bookmarks, coordinate goto, nominated geocoders, etc.). |
| **12** | **Manage plugins** | Opens the **Plugin Manager** (:material-puzzle-outline:) (`...`) to install, enable, disable, or remove [QField application and project plugins](../general/plugins.md). |
| **13** | **Maximize feature form** | Expands opened feature attribute forms to full-screen height instead of a partial drawer overlay. |
| **14** | **Open feature form for single feature identification** | Automatically opens the attribute form directly when tapping the map identifies only a single feature, skipping the intermediate feature list (:material-format-list-bulleted:). |
| **15** | **Fixed scale navigation** | Pans to search results (:material-magnify:) while keeping your current map zoom scale unchanged; when disabled, QField both pans and zooms to fit the target feature. |
| **16** | **Auto-zoom to identified feature(s)** | Automatically zooms the map canvas to frame all identified features—or the selected individual feature when its attribute form opens. |
| **17** | **Appearance** | Switches QField's color theme between *System*, *Light theme*, and *Dark theme*. |
| **18** | **Font size** | Scales UI text size across menus, labels, and attribute forms (*Tiny*, *Small*, *Normal*, *Large*, or *Extra Large*) for outdoor readability. |
| **19** | **Language** | Overrides the *system* locale with a specific interface language, with a direct link to contribute translations on Transifex. |

### Network & Advanced

| # | Setting | Description |
| :---: | :--- | :--- |
| **20** | **Enable proxy** | Configures an HTTP/SOCKS network proxy server to route QField's web service and QFieldCloud traffic through corporate networks or VPNs. |
| **21** | **Render preview content around visible map canvas** | Pre-renders map tiles slightly outside the visible viewport so panning and zooming feel smooth without blank edges. |
| **22** | **Enable auto-save mode** | Saves newly digitized features immediately once a valid geometry and all constraints are met, and commits attribute edits right away without tapping the confirm button (:material-check-circle:). |
| **23** | **Send anonymized metrics** | Shares anonymous usage telemetry to help improve QField stability and user experience. |
| **24** | **Show news on the welcome screen** | Displays release highlights and helpful tips on the **Welcome Screen** (:material-home-outline:). |

---

## 3. QField Settings — Positioning Tab
:material-tablet: Fieldwork

The **Positioning** tab configures internal and external [GNSS receivers](../navigation-and-positioning/gnss.md), RTK/NTRIP correction presets, map-following behavior, vertex `M` values, positioning accuracy thresholds, antenna pole compensation, and NMEA diagnostic logging.

!![QField Settings - Positioning Tab](../../assets/images/ui-overview-settings-positioning.png,800px)

### Positioning Device & RTK/NTRIP

| # | Icon | UI Element | Description |
| :---: | :---: | :--- | :--- |
| **1** | — | **Positioning device in use** | Dropdown selector to switch between the device's **Internal device** GNSS receiver and any saved external receivers connected via Bluetooth, TCP, UDP, or Serial port. |
| **2** | — | **Add / Edit / Remove Receiver** | Action buttons to register a **new** external GNSS receiver (**Add**), modify connection parameters of the selected external device (**Edit**), or delete a saved receiver profile (**Remove**). |
| **3** | — | **Device Connection Status Bar** | Displays the live connection status of the selected external positioning receiver (for example, `Connected to Happy Mini Q`) and lets you trigger a manual reconnect if needed. |
| **4** | **:octicons-sliders-24:** | **Enable NTRIP corrections** | Toggle switch to activate QField's built-in NTRIP RTK client, paired with the NTRIP settings button (**:octicons-sliders-24:**) to configure caster credentials, mountpoints, and [saved NTRIP presets](../navigation-and-positioning/gnss.md#managing-ntrip-presets). |
| **5** | — | **NTRIP Caster Status & Data Stream** | Shows the active NTRIP preset name, selected mountpoint, incoming/outgoing RTCM byte counters, and a live connection indicator dot. |

### Map Canvas

| # | Setting | Description |
| :---: | :--- | :--- |
| **6** | **Show position information** | Displays an information bar on the map canvas showing live coordinates (in your project CRS), altitude, speed, RTK fix status, and horizontal/vertical accuracy. |
| **7** | **Behavior when locked to position** | Controls map rotation while the canvas is locked to your GNSS position: *Follow position only* (fixed North), *Follow position and compass orientation*, or *Follow position and movement direction*. |

### Digitizing & Editing

| # | Setting | Description |
| :---: | :--- | :--- |
| **8** | **Measure (M) value attached to vertices** | Selects which GNSS metric (*Timestamp*, *Ground speed*, *Bearing*, *Horizontal/Vertical accuracy*, *PDOP*, *HDOP*, or *VDOP*) is stored in the `M` coordinate when digitizing onto M-enabled layers while locked to position. |
| **9** | **Activate accuracy indicator** | Displays a color-coded quality badge (<span style="color:red">:material-circle:</span> bad, <span style="color:orange">:material-circle:</span> medium, <span style="color:green">:material-circle:</span> excellent) on the positioning button and crosshair (:material-crosshairs:). |
| **10** | **Bad accuracy threshold** | Distance value (in meters) above which GNSS precision is flagged as poor (<span style="color:red">:material-circle:</span>). |
| **11** | **Excellent accuracy threshold** | Distance value (in meters) below which GNSS precision is flagged as high quality (<span style="color:green">:material-circle:</span>); values between the two thresholds display in yellow/orange (<span style="color:orange">:material-circle:</span>). |
| **12** | **Enforce accuracy requirement** | Prevents adding vertices while locked to your GNSS position whenever the current accuracy is worse than the **Bad accuracy threshold**. |
| **13** | **Enable averaged positioning requirement** | Requires collecting and averaging a minimum number of GNSS position samples (by pressing and holding <span style="color:green">:material-plus-circle:</span>) before a vertex is recorded. |

### Elevation Adjustment & Advanced

| # | Setting | Description |
| :---: | :--- | :--- |
| **14** | **Antenna height compensation** | Enables entering your physical survey pole height + antenna phase center offset (in meters), automatically subtracting it from all recorded `Z` elevation values. |
| **15** | **Skip altitude correction** | Uses raw altitude values reported directly by the GNSS receiver without applying vertical datum transformations implied by the project CRS. |
| **16** | **Vertical grid shift in use** | Selects a local geoid / vertical datum grid file (`.tif`, `.gtx`, `.gsb`, or `.byn` placed in `[App Directory]/QField/proj`) to convert ellipsoidal heights into orthometric elevations. |
| **17** | **Log NMEA sentences from device to file** | *Visible when an external GNSS receiver is active.* Records raw incoming NMEA streams into `[App Directory]/QField/logs` for troubleshooting receiver hardware. |

---

## 4. QField Settings — Variables Tab
:material-tablet: Fieldwork

The **Variables** tab lets you create and manage custom global device [variables](../data-collection/variables.md) alongside read-only environment variables exposed by QField, QFieldCloud, and the QGIS engine. You can reference any `@variable_name` in QGIS expressions for attribute default values, constraints, map symbology, and conditional form visibility. *(When a project is actively open, **Project variables** defined in the `.qgs`/`.qgz` file also appear in this tab.)*

!![QField Settings - Variables Tab](../../assets/images/ui-overview-settings-variables.png,400px)

| # | Icon | UI Element | Description |
| :---: | :---: | :--- | :--- |
| **1** | — | **Global variables Header** | Groups editable global variables stored on your mobile device and shared across all projects opened on the device. |
| **2** | — | **Editable Custom Variable Input** | Text box for defining or updating the value of a custom global variable (such as `@lang` or `@operator_name`) used in QGIS expressions. |
| **3** | :material-trash-can-outline: | **Delete Custom Variable** | Removes the corresponding user-created global variable from your device. |
| **4** | — | **QFieldCloud Session Variables** | Read-only variables populated automatically from your active QFieldCloud session: `@cloud_teams`, `@cloud_useremail`, and `@cloud_username`. |
| **5** | — | **QGIS & Device System Variables** | Read-only system metadata variables populated by QField, including `@qgis_locale`, `@qgis_os_name`, `@qgis_platform`, `@qgis_release_name`, `@qgis_short_version`, `@qgis_version`, `@qgis_version_no`, and `@user_account_name`. |
| **6** | <span style="color:green">:material-plus:</span> | **Add a new variable** | Prompts you to enter a variable name and appends a new editable global variable field to the list. |

---

## 5. Main Project Map Canvas
:material-tablet: Fieldwork

The **Main Map Canvas** is your primary workspace for viewing layers, searching features, monitoring GNSS positioning, and collecting or editing spatial data. Floating toolbars adapt automatically depending on whether you are in **Browse Mode** (:material-map:) or **Digitize Mode** (:material-pencil:), as well as which [map decorations](../../how-to/qfield-interface/decorations.md) and temporal settings are enabled in the QGIS project.

!![QField Main Project Map Canvas](../../assets/images/ui-overview-map-canvas.png,400px)

### Top Bar & Canvas Overlays

| # | Icon | UI Element | Description |
| :---: | :---: | :--- | :--- |
| **1** | :material-menu: | **Side Dashboard Button** | Opens the **[Side Dashboard](#6-side-dashboard)** (:material-menu:) to switch between **Browse Mode** (:material-map:) and **Digitize Mode** (:material-pencil:), toggle layer visibility, switch map themes, open **3D Map View** (:material-video-3d:), manage markups, or sync with QFieldCloud (:material-cloud:). |
| **2** | — | **Title & Grid Decorations** | Displays the project's **Title Label** (here *Bee Farming*) and coordinate **Grid** overlay when [map decorations](../../how-to/qfield-interface/decorations.md) are enabled in QGIS (*View > Decorations*). |
| **3** | <span style="color:green">:material-magnify:</span> | **Search Bar Button** | Opens the [Search Bar](../qfield-interface/search.md) (:material-magnify:) to find layer features, jump to coordinates, locate spatial bookmarks, scan QR/barcodes, or trigger calculator and geocoding filters. |
| **4** | :material-history: | **Temporal Filtering Button** | *Visible when temporal layers are configured.* Opens the [temporal controller](../../how-to/advanced-how-tos/temporal-filtering.md) bar to filter map features dynamically across date and time ranges. |

### Digitizing Options Toolbar *(Visible in Digitize Mode)*

| # | Icon | UI Element | Description |
| :---: | :---: | :--- | :--- |
| **5** | :material-pencil: | **Digitizing Options Toggle** | Expands or collapses quick-access digitizing controls in **Digitize Mode** (:material-pencil:). |
| **6** | :material-math-compass: | **COGO (Coordinate Geometry)** | Opens the [COGO framework](../data-collection/cogo-framework.md) (:material-math-compass:) to place points or vertices using exact coordinates, distance and bearing offsets, or two-circle intersections. |
| **7** | :material-magnet: | **Snapping Toggle** | Enables or disables [vertex and segment snapping](../data-collection/digitize.md#snapping) (:material-magnet:) according to the snapping tolerances configured in the QGIS project. |
| **8** | — | **Topological Editing Toggle** | Enables or disables [topological editing](../data-collection/digitize.md#topological-editing) so moving shared vertices automatically updates adjacent connected features. *(When actively drawing lines or polygons, the **Snap to Common Angle** button also appears in this toolbar.)* |

### Center Canvas, Navigation & Bottom Controls

| # | Icon | UI Element | Description |
| :---: | :---: | :--- | :--- |
| **9** | :material-crosshairs: | **Crosshair & Live GNSS Marker** | The coordinate cursor (:material-crosshairs:) marks the exact map position where new points or vertices will be placed, shown here centered over the blue live GNSS location dot and precision halo. |
| **10** | `+` / `-` | **Zoom Controls** | Zooms the map canvas in (`+`) or out (`-`) with single taps (enabled via *Show zoom controls* in **General Settings**). |
| **11** | — | **Scale Bar** | Dynamic distance scale bar in the bottom-left corner; tap it to select from predefined project scales if configured in QGIS. |
| **12** | — | **Image & Copyright Decorations** | Displays custom project **Image** (logo) and **Copyright** text decorations configured in QGIS—here dynamically evaluating live `Lat`, `Lon`, and `Scale` expressions. |
| **13** | :material-crosshairs-gps: | **Positioning (GNSS) Button** | Toggles live [GNSS positioning](../navigation-and-positioning/gnss.md) on or off (turns blue when locked to your current location; long-press to open positioning actions). The colored badge dot indicates live accuracy status (<span style="color:red">:material-circle:</span> bad, <span style="color:orange">:material-circle:</span> medium, <span style="color:green">:material-circle:</span> excellent). |
| **14** | <span style="color:green">:material-plus:</span> | **Add Feature / Add Vertex Button** | In **Digitize Mode** (:material-pencil:), creates a point feature at the crosshair (:material-crosshairs:) on point layers, or places a vertex (<span style="color:green">:material-plus-circle:</span>) when digitizing lines and polygons. |
| **15** | — | **Digitizing Information Bar** | Displays the active editable layer (here the *Apiary* point layer) where new features will be stored. Tap the bar to switch to another editable layer or [markup collection](../data-collection/markups.md) without opening the **Side Dashboard** (:material-menu:). |

---

## 6. Side Dashboard
:material-tablet: Fieldwork

Open the **Side Dashboard** (:material-menu:) by tapping the menu button in the top-left corner of the map canvas (or swiping in from the left screen edge). From here, you can trigger project-wide tools, switch map themes, manage markup collections, control layer visibility and legend actions, or toggle between **Browse Mode** (:material-map:) and **Digitize Mode** (:material-pencil:).

!![QField Side Dashboard](../../assets/images/ui-overview-side-dashboard.png,400px)

### Top Action Toolbar & Project Header

| # | Icon | UI Element | Description |
| :---: | :---: | :--- | :--- |
| **1** | :material-arrow-left: | **Close Side Dashboard** | Closes the **Side Dashboard** (:material-menu:) and returns to the active map canvas. |
| **2** | :material-ruler: | **Measuring Tool** | Activates the [Measuring Tool](../qfield-interface/measuring-tool.md) to measure 2D/3D distances, bearings, perimeters, areas, and elevation profiles. |
| **3** | :material-video-3d: | **3D Map View** | Opens the [3D Map View](../qfield-interface/3d-map-view.md) (:material-video-3d:) to explore 3D terrain, identify features, and perform terrain-aware 3D measurements. |
| **4** | :material-printer-outline: | **Print to PDF** | Exports a configured QGIS [print layout or atlas](../data-collection/print-to-pdf.md) (:material-printer-outline:) directly to a PDF document. |
| **5** | <span style="color:blue">:material-cloud:</span> | **QFieldCloud Status & Sync** | Opens the [QFieldCloud synchronization](../../get-started/tutorials/get-started-qfc.md#synchronization-with-qfieldcloud) panel (displays :material-cloud-outline: when signed out, <span style="color:blue">:material-cloud:</span> when connected, or :material-cloud-alert: with a badge when pending local changes or remote updates exist). |
| **6** | :material-folder-cog: | **Project Folder** | Opens the active project's local directory (:material-folder-cog:) to inspect files and cloud sync badges, [export datasets or `.zip` backups](../general/storage.md#3-exporting-modified-projects-and-datasets), or update local projects from an archive. |
| **7** | :material-dots-vertical: | **More Options Menu** | Opens additional application tools (:material-dots-vertical:), including **Settings** (**:octicons-sliders-24:**), the **Plugin Manager** (:material-puzzle-outline:), the **Message Log**, and **About QField**. |
| **8** | :material-information-outline: | **Project Title & Info** | Displays the active project title (*Bee Farming*); tapping the info icon opens project metadata and abstract details configured in QGIS. |

### Map Themes, Markups & Layer Legend

| # | Icon | UI Element | Description |
| :---: | :---: | :--- | :--- |
| **9** | — | **Map Theme Selector** | Switches between predefined QGIS [Map Themes](../qfield-interface/map-interaction.md) (such as *Species*), updating layer visibility, active symbology styles, and preset active editing layers at once. |
| **10** | <span style="color:green">:material-plus:</span> | **Create Collection** | Creates a new [Markup Collection](../data-collection/markups.md) to group freehand map sketches and field notes. |
| **11** | :material-eye: | **Markup Collection Item** | Toggles visibility of a markup collection (*Default collection*) on the map canvas; long-press or double-tap the collection to zoom to its extent (:material-arrow-expand-all:), view its item list (:material-format-list-bulleted:), or share its `.geojson` file. |
| **12** | — | **Collapse All / Expand All** | Collapses or expands all layer groups and categorized symbol trees in the **Legend** with a single tap. |
| **13** | — | **Active Layer Highlight** | Highlights the currently selected layer (green bar on *Apiary [35]* showing its total feature count `[35]`). Tap any layer to make it active, or long-press it to open layer properties (*Zoom to layer* :material-arrow-expand-all:, *Show features list* :material-format-list-bulleted:, *Setup tracking* :material-walk:, opacity slider, and *Reload data*). |
| **14** | :material-eye: | **Categorized Symbology Node** | Toggles visibility of individual rule-based or categorized symbol classes (such as *European honey bee [6]*) and displays per-category feature counts. |
| **15** | — | **Layer Group** | Collapsible container (*Fields*, *Basemaps*, *Tables*) that toggles visibility across all nested child layers at once. |
| **16** | :material-eye-off-outline: | **Hidden / Scale-Filtered Layer** | Grayed-out legend label (*Offline Local OpenStreetMap*) indicating a layer whose visibility is currently turned off or outside its configured scale-dependent visibility range. |

### Bottom Bar & Mode Switcher

| # | Icon | UI Element | Description |
| :---: | :---: | :--- | :--- |
| **17** | :material-home-outline: | **Return home** | Leaves the active map canvas and returns to the **Welcome Screen** (:material-home-outline:) to switch projects (long-press to access home screen lock options :material-lock-outline: if configured). |
| **18** | :material-map: | **Browse Mode** | Switches QField to **Browse Mode** (:material-map:) for panning, identifying features, and editing existing attributes without modifying geometries. |
| **19** | <span style="color:green">:material-pencil:</span> | **Digitize Mode** | Switches QField to **[Digitize Mode](../data-collection/digitize.md)** (:material-pencil:) (highlighted in green when active) to add new features, draw markups, or edit existing geometries. |

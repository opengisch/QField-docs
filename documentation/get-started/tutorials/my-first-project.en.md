---
title: My first project
long_title: My first project using QGIS and QField with QFieldCloud
tx_slug: documentation_get-started_tutorials_myfirstproject
---

# My first project

This page walks through a step-by-step example of how to prepare a simple QField project containing a point layer, a line layer, and a basemap, including configuring an attribute form and layer styling.
Alternatively, if you are familiar with the XLSForm standard and want to reuse existing survey forms, you can use our [XLSForm Converter](../../how-to/advanced-how-tos/xlsforms-plugin.md) to generate QField ready projects.

## Step-by-step Example

**Use case**

!![Maya Mielena](../../assets/images/maya_waving.gif, 100px)

*Hi, my name is Maya Mielena, I am a retired GIS Specialist, and I will show you how to prepare a simple QGIS project so that you can use it inside the QField application.*
*We will create a dedicated project folder containing our QGIS project file and a GeoPackage (`.gpkg`) with a point layer and a line layer.*
*This will allow you to go out into nature, record your personal points of interest, and track your walk using the line layer.*

*Let's get started!*

## QGIS Project - Adding new data

!!! Workflow

    1. Create a new empty folder on your computer for your project (for example, `my_first_project`), open a new QGIS project on your desktop, and save the project (`Project > Save...`) inside that folder as `my_first_project.qgz`.
    2. Add a basemap of your choice to the project:
        - In the **Browser** panel on the top left of the QGIS window, expand **XYZ Tiles**.
        - Double-click **OpenStreetMap** to add the standard OpenStreetMap basemap.
    !![Adding a basemap](../../assets/images/new-project-empty-window.png,800px)
    3. Locate your area of interest using the *OSM Place Search* plugin, which lets you search OpenStreetMap place features directly in QGIS:
        1. In the top menu bar, navigate to _Plugins > Manage and Install Plugins..._.
        2. Search for **OSM Place Search** and click **Install Plugin**.

        !![OSM Place Search Plugin](../../assets/images/new-project-osmplugin.png)
    4. Enter your place of interest in the new **OSM place search** panel on the side.
    5. Add the area boundary to your project as a feature by clicking the middle button (*Create mask*) at the bottom of the plugin panel.
    !![New PoI](../../assets/images/new-project-poi.png,800px)
    6. A new temporary scratch layer appears in your **Layers** panel.

### 1. Adding a point layer

!!! Workflow

    1. Navigate to _Layer > Create Layer > New GeoPackage Layer..._.
    !![New Vector layer](../../assets/images/new-project-vectorlayer.png)
    2. Under **Database**, click `...`, navigate into your `my_first_project` folder, and give your GeoPackage a general name (for example, `field_data.gpkg`). Then enter a **Table name** (such as `pois`).
    **Note:** A single GeoPackage can store multiple vector and raster layers (points, lines, and polygons).
    3. Select **Point** as the **Geometry type** and **EPSG:3857 - WGS 84 / Pseudo-Mercator** as the coordinate system.
    We will add fields for a name, entry date, revisit toggle, category dropdown, photo attachment, and general notes.
    4. Add the following fields to the **Fields List** and click **OK**:

    | Attribute | Data type |
    | --- | --- |
    | `Name` | *Text (string)* |
    | `Entrydate` | *Date* |
    | `Visit` | *Boolean* |
    | `Category` | *Text (string)* — Used for a dropdown list of point-of-interest categories |
    | `Attachment` | *Text (string)* |
    | `Notes` | *Text (string)* |

### 2. Adding a line layer

Next, create a line layer inside the same GeoPackage to record your movement track in the field:

!!! Workflow

    1. Navigate to _Layer > Create Layer > New GeoPackage Layer..._ again.
    2. Select the **same GeoPackage file** (`field_data.gpkg`) under **Database**, enter a new **Table name** (such as `tracks`), and set **Geometry type** to **LineString** (`EPSG:3857`).
    !![Line Layer](../../assets/images/new-project-anotherlayer.png,800px)
    3. Add the following fields:

    | Attribute | Data type |
    | --- | --- |
    | `Name` | *Text (string)* |
    | `Entrydate` | *Date* |
    4. Click **OK** and choose **Add New Layer** when prompted so QGIS adds the table alongside your existing point layer.

### 3. Saving the temporary layer in the GeoPackage

Because the area of interest was added earlier as a **temporary scratch layer**, it would be lost upon closing QGIS unless saved permanently into our GeoPackage:

!![Make permanent](../../assets/images/new-project-make-permanent.png,800px)

!!! Workflow

    1. Right-click the temporary layer in the **Layers** panel and select **Make Permanent...**.
    2. Select **GeoPackage** as the format, choose the `field_data.gpkg` file inside your `my_first_project` folder, and enter a **Layer name** (such as `area_of_interest`).
    **Watch out:** When QGIS asks whether to overwrite the file or add a new layer, choose **Add New Layer**.

## QGIS Project - Attribute configuration

### Form configuration of the PoI layer

Now that all required datasets are stored inside our project folder, configure the attribute form for structured field data entry:

!!! Workflow

    1. Right-click the **PoIs** layer and navigate to _Properties > Attributes Form_.
    !![Vector properties](../../assets/images/new-project-properties.png)
    2. Select **Drag and Drop Designer** from the top dropdown menu to customize the layout of your form.
    !![Default Attribute Form](../../assets/images/new-project-properties-attribute.png)
    3. Select the auto-generated `fid` field under **Form Layout** and click the red minus button to hide it from the form.
    4. Click **Name** and inspect the **Widget Display** options on the right-hand side:
    !![Widget Display](../../assets/images/new-project-properties-attri-overview.png,800px)
        - Toggle whether the field label is shown on the attribute form.
        - Set a user-friendly **Alias** if your underlying field name uses underscores or technical abbreviations.
        - Choose from supported QField [widget types](../../how-to/project-setup/attributes-form.md#attribute-form-configuration).
    5. Keep the **Notes** field set to **Text Edit** (optionally enabling **Multiline**), then click **OK**.

#### Default Values

*Maya does not want to enter the date manually every time—let's configure a default value in QGIS.*

!!! Workflow

    1. Select the **Entrydate** field:
        1. Ensure **Widget Type** is set to **Date/Time** and customize the display format if desired.
        2. Under **Defaults**, enter `now()` (or `format_date(now(), 'dd MMMM yyyy')` if using a text-formatted date) as the **Default value** so the field populates automatically when creating a point.
        !![Date widget](../../assets/images/new-project-properties-attri-date.png, 800px)
    2. Select the **Visit** field and set its **Alias** to `"Worth the visit?"`.

#### Value Map Configuration

*For the **Category** field, Maya wants a dropdown list of location types using the **Value Map** widget.*

!!! Workflow

    1. Select the **Category** field and change **Widget Type** to **Value Map**.
    2. Enter the following categories into the table:

    | Value | Description |
    | --- | --- |
    | `Photo_point` | Photo point |
    | `Restaurant` | Good Restaurant |
    | `Accommodation` | Hotel |
    | `Attraction` | Tourist Spot |
    | `Nature` | Nature Spot |
    | `Other` | Other |

    !![Value map](../../assets/images/new-project-properties-attri-valuemap.png, 500px)

#### Attachment Configuration

_Maya certainly also needs some photos in her layer, hence she has added the field attachment.
But this needs to be configured accordingly_

!!! Workflow

    1. Select the **Attachment** field and change **Widget Type** to **Attachment**:
        - Set **Storage Path** to **Relative to project path** so captured photos are stored relative to your project folder rather than using desktop-specific absolute paths.
        - Under **Integrated Document Viewer**, set **Type** to **Image** to display photo previews directly in the form and show the camera quick-action button in QField.

### Form configuration and tracking setup for the Tracks layer

*Maya wants tracking to start smoothly without filling out a form manually each time she starts walking. We can pre-configure tracking and suppress the attribute form in the layer properties.*

!!! Workflow
    1. Right-click the **Tracks** layer and open _Properties > QField_.
    2. Enable **Tracking session** and configure a distance-based or time-based vertex interval (for this tutorial, enable **Minimum distance**).
    3. Switch to the **Attributes Form** tab and select **Drag and Drop Designer**.
    4. Configure the fields under **Form Layout**:
        - **fid**: Remove from the form layout.
        - **Name**: Set the **Default value** expression to `@cloud_username`.
        - **Entrydate**: Set the **Default value** expression to `now()`.
    5. At the top right, change **Show form on add feature** to **Hide form on add feature** so tracking starts immediately in the background.
    6. Click **OK**, then save your QGIS project (*Project > Save* or `Ctrl+S`).
    !![Enabling Tracking](../../assets/images/new-project-tracking-session-setup.png,800px)

## Connecting to QFieldCloud

*Instead of copying project files manually via USB cable, Maya uses QFieldCloud and the QFieldSync plugin to upload her project folder to the cloud and synchronize it directly to her smartphone.*

### Installing QFieldSync

!!! Workflow

    1. Navigate to _Plugins > Manage and Install Plugins..._.
    2. Search for **QFieldSync** and click **Install Plugin**.
    !![QFieldSyncPlugin](../../assets/images/install_qfieldsync.png)
    3. A new QFieldSync toolbar appears in QGIS: !![Toolbar](../../assets/images/qfieldsync_toolbar.png,350px)
    4. Click the blue cloud icon in the QFieldSync toolbar to open the login screen and sign in with your QFieldCloud username and password (or click the registration link if you do not have an account yet).
    5. Once logged in, the **QFieldCloud Projects Overview** window displays all cloud projects accessible to your account (empty if you just registered).

### Creating and uploading your QFieldCloud project

*Before creating the cloud project, make sure your QGIS project (`my_first_project.qgz`) is saved at the root of your `my_first_project` folder alongside `field_data.gpkg`, and that this folder contains no other `.qgs` or `.qgz` project files.*

!!! Workflow

    1. Open the **QFieldCloud Projects Overview** window in QGIS.
    2. Click the **Create new project** button (blue cloud icon) at the bottom left of the window.
    3. On the **Create a new cloud project** introduction page, review the local directory requirements and click **Next**.
    4. Configure your cloud project details:
        - **Project name** and **Description:** Automatically pre-filled from your open QGIS project; adjust them if needed.
        - **Owner:** Defaults to your personal account (if you belong to an organization, you can select the organization from the dropdown).
        - **Local directory:** Automatically pre-filled with the folder of your currently saved QGIS project (`my_first_project`). Confirm that all project datasets reside inside this folder with your single `.qgz` file at its root.
    5. Click **Create** to create the new blank project on QFieldCloud and link it to your local directory.
    6. Upload your project files to QFieldCloud by clicking the **Synchronize** button (cloud with arrows) in the QFieldSync toolbar (or directly from the project list) and clicking **Perform Actions** to push your local `.qgz` and `.gpkg` files to the cloud.
    ![type:video](../../assets/videos/create_cloud_project.webm)

Once the upload finishes, synchronizing again displays *The locally stored cloud project is already synchronized with QFieldCloud, no action is required.*

*Congratulations! You have created and synchronized your first cloud project and are ready to map in QField.*

### QField

!!! Workflow

    1. Open the **QField** app on your mobile device.
    2. Tap **QFieldCloud projects** and sign in with the same credentials used in QGIS.
    !![Welcome](../../assets/images/getting_started_splashscreen.png,250px)
    3. Locate your newly uploaded project in the list and tap it to download it to your device.

Now you are ready to start mapping! QField will prompt you to grant location permissions if you haven't already, allowing your configured tracking layer to record your walk.

*Maya is thrilled—she will use this project on every hike out in nature, just like the OPENGIS.ch team. Happy mapping with QField and QFieldCloud!*

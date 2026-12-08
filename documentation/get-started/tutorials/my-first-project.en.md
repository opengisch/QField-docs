---
title: My first project
long_title: My first project using QGIS and QField with QFieldCloud
tx_slug: documentation_get-started_tutorials_myfirstproject
---

# My first project

This page will go through a step by step example of how to prepare a simple QField project containing a points layer, a line layer and a basemap.
It will include the configuration of a simple attribute form and the styling of the feature layer.
As an alternative if you are familiar with the XLSForm standard  and want to re-use an existing forms, you can also use our [XLSForm Converter](../../how-to/advanced-how-tos/xlsforms-plugin.md) to convert forms into QField-ready projects.

## Step-by-step Example

**Use case**

!![Maya Mielena](../../assets/images/maya_waving.gif, 100px)

*Hi, my name is Maya Mielena, I am a retired GIS Specialist and I will show you how to prepare a simple QGIS project so that you can use it inside the QField application*
*We will create a GeoPackage (.gpkg) containing a point layer and a line layer.*
*This will allow you to go out into nature and record your personal points of interests and track yourself using the line layer.*

*Let's get started!*

## QGIS Project - Adding new data

!!! Workflow

    1. Open a new QGIS Project on your desktop.
    2. Add a basemap of your choice to the project.

         1. Under the browser on the top left of the QGIS window you will find the dropdown *XYZ Tiles*.
         2. From there you can add the OpenStreetMap basemap, which is the most commonly used basemap.
    !![Adding a basemap](../../assets/images/new-project-empty-window.png,800px)

We will now locate our area of interest.
There exists a very useful QGIS plugin called *OSM Place Search*, which allows you to browse through the different place features available in the OpenStreetMap data.

!!! Workflow

    1. Under *Plugins* in the Menu toolbar direct to *Manage and Install Plugins*
    2. In the search bar type *OSM Place Search* and install the plugin

        !![OSM Place Search Plugin](../../assets/images/new-project-osmplugin.png)

    4. A new window should appear in the side panel where you can enter your place of interest
    5. Add it to your project as a feature by clicking on the middle button at the bottom of the plugin interface.

        !![New PoI](../../assets/images/new-project-poi.png,800px)

    6. A new feature layer will be available as a temporary layer in your project.

### Adding a new layer:

!!! Workflow

    1. Click on *Layer* and  create a new *Vector Layer*
        !![New Vector layer](../../assets/images/new-project-vectorlayer.png)
    2. Give your GeoPackage a general name.
    Additionally give a name to the table (which we are about to create).
    **To Note**: A GeoPackage can consist of several layers, including points, lines, polygons and raster layers.
    3. Select ***Point*** as your geometry type and select the *EPSG:3857 WGS84/Pseudo-Mercator* as your coordinate system.
        We will add a few fields to our layer including a name, a date, a field for a photo, a field for categorizing the point and a boolean field, which we will use to indicate whether it is worth to revisit the point or not.
        Finally, we will add another field where you can add general notes.
    4. Add the following:

        | Attribute | Data type|
        | --- | ---|
        | Name | *string* |
        | Entrydate | *date*|
        | Visit | *Boolean*|
        | Category | *string* --- We will use this to create a dropdown list from which you can select the point of interest category|
        | Attachment | *string* |
        | Notes | *string* |

### Adding a Line layer

We will create another layer within the GeoPackage corresponding to a line layer.
You can use it to track yourself when going into the field.

!!! Workflow

    1. Add a new layer as previously.
    2. Select the same GeoPackage as *file name* but give the *table* a different name.
        !![Line Layer](../../assets/images/new-project-anotherlayer.png,800px)
    3. Add the following fields:

        | Attribute | Data type|
        | --- | ---|
        | Name | *string* |
        |Date | *date* |

### Saving the temporary layer in GeoPackage

Remember that we have added our area of interest as a ***temporary layer*** meaning that after closing the project we will not be able to access the layer anymore.
Therefore, we will save the layer within the just newly created GeoPackage.

!!! Workflow

    1. Right-click on the layer and select ***Make Permanent***
    2. Find the GeoPackage file that you just created and add an appropriate name to the PoI layer.
    Watch out: QGIS will ask you whether you wish to ***add new*** or to ***overwrite*** the layer.
    Of course, you choose to ***add new*** the layer.
    !![Make permanent](../../assets/images/new-project-make-permanent.png,800px)

### QGIS Project - Attribute configuration

#### Form Configuration of the PoI Layer

Now we have all the essential data in the QGIS project that we need for the data collection.
However, in order to have a well structured form we need to configure the attribute form, via the file properties.

!!! Workflow

    1. Direct to PoIs layer *Properties* > *Attribute Form*
    !![Vector properties](../../assets/images/new-project-properties.png)
    2. Select **Drag and Drop Designer** from the dropdown.
    From here you can control the appearance of your form.
    !![Default Attribute Form](../../assets/images/new-project-properties-attribute.png)
    We do not need to edit the *fid* field.
    QGIS creates this for every GeoPackage by default.
    3. Remove the **fid** field from the visible fields by pressing the <span style="color:red">:material-minus:</span> on the window.
    4. **Name**: Click on **Name** and look at the Widget Display options on the right-hand side.
    !![Widget Display](../../assets/images/new-project-properties-attri-overview.png,800px)
    The widget display let`s you customise the appearance of your form.
    You can keep it simple or set complex rules and constraints depending on your use case.
    Today, we will keep it simple.
        1. Here you can decide whether you want to display the name of your field inside the attribute form.
        2. If you have a technical field name with underscores or other special characters you can add an **Alias** to make it nicer for the data user.
        3. There exist several types of [widgets](../../how-to/project-setup/attributes-form.md#attribute-form-configuration).
    5. For the field **Visit** you can just change the **Alias** to something more readable like *"Worth the visit?"*
    6. For the **Notes** field you can just use the widget type to **Text Edit**.

#### Setting default values

*Maya does not want to enter the date new every time.*
*What a good thing one can set default values in QGIS*

!!! Workflow

    1. Open the widget display of the **Entrydate** attribute.
    2. If not already done, change the widget type to date/time.
    You can customise the appearance of your date by changing the custom display format.
    3. To not have to add a new date every time, add a default value using the following expression `format_date(now(),'dd MMMM yyyy')`.
        This will populate the field with the time when the data point is created.

        !![Date widget](../../assets/images/new-project-properties-attri-date.png, 800px)

#### Value map

_The **Category** field is a bit more interesting.
Maya wants to have a dropdown list from which she can select what type of location it is.
Luckily, there is a widget type called value map, where we can enter some categories._

!!! Workflow

    1. Open the widget display for the **Category** field and change the widget type to **Value map**
    2. Enter some relevant categories to the value map

        | Key | Description|
        | ---| ---|
        |Photo_point| Photo point |
        |Restaurant| Good Restaurant|
        |Accommodation| Hotel |
        |Attraction| Tourist Spot|
        |Nature| Nature Spot|
        | Other | Other |

    !![Value map](../../assets/images/new-project-properties-attri-valuemap.png, 500px)

#### Configuring the attachment widget

!!! Worfklow

    1. Change the widget type of the **Attachment** field to **Attachment**.
    This will save the path of the where the image is stored.
    2. You can also set the preferred document type under the integrated file viewer.
    This will not only display the attachment directly in the form, but it will also set the default attachment type to the one you have selected.
    **NOTE:** Change the path to *relative path* so that it is relative to the project folder that you are working in and not the *absolute path*.

#### Form Configuration and Tracking Enabling of Tracks layer

*Fantastic, we have successfully configured the form of the PoI layer.
Maya wants to track herself immediately when starting to walk rather than having to set it up manually. Luckily this can be done by setting up the tracking session in the QGIS project file*.

!!! Workflow

    1. Direct to the **Tracks** *Properties* > *QField*
    2. Enable the Tracking session and set the required parameter.
    You can decide whether you want to add vertices based on a temporal value or based on distance.
    We will use the latter option for this purpose.
    !![tracking settings in QField](../../assets/images/tracking-settings.png,350 px)
    You will configure the attribute form in such a way that it automatically populates the attribute fields when starting a new session.
    Furthermore, you will ***hide*** the attribute form so that the tracking just runs in the background.
    3. Direct to the **Attribute Form**.
    4. Choose the **Drag and Drop Designer** again from the dropdown.
    5. Configure the attribute form accordingly:

        - **fid**: Remove this field
        - **Name**: Set a default value to `@cloud_username`
        - **Entrydate**: Set a default value to  `now()`
    6. Finally, once done from the top right of the window, change the dropdown option from **Show form on add feature** to **Hide Form on Add Feature**.
    7. Change to **QField settings** enable the checkbox next to the tracking session.
    8. Also enable the **distance requirement** checkbox and leave the default **30 meters**.
    7. Click **OK**.
    !![Enabling Tracking](../../assets/images/new-project-tracking-session-setup.png,800px)

### Connecting to QFieldCloud

*Maya does not want to copy the QGIS project manually to her mobile device.
Instead she wants to use QFieldCloud, allowing her to simply synchronize the prepared QGIS project to the cloud and then download it to her smartphone.
For this she has downloaded the QFieldSync Plugin, which she describes as the **'portal to QFieldCloud'**.
In fact, it is a plugin that can be used to package and transform a QGIS project into a format that QField can read.*

#### Installing QFieldSync

!!! Workflow

    1. Direct to *Plugins* > *Manage and Install Plugins* > *Not Installed*.
    2. Search for **QFieldSync** and install it.

     ![QFieldSyncPlugin](../../assets/images/install_qfieldsync.png)
    3. In QGIS a new toolbar should appear ![Toolbar](../../assets/images/qfieldsync_toolbar.png)
    4. When clicking on the blue cloud a new window will open where you can login to QFieldCloud with your username and password.
    If you have no username you can directly register following the link.
    5. Once you have successfully logged into QFieldCloud a new window will appear showing all available projects that are stored and available to your profile.
    **Note:** If you just registered, the list will, of course, will be empty.

#### Creating QFieldCloud Project

*Now it is time to create your first QFieldCloudProject*

!!! Workflow

    1. Open the QFieldCloud Window.
    2. Click on the <span style="color:blue">:material-cloud-plus:</span> with the star on the bottom left of the window.
    Ensure that all your data are saved in the same directory.
    !![Create Project](../../assets/images/create_project.png)
    3. Give your project a name and a description.
    4. By default you will be set as the owner of the project.
    **Note:** In the case that you are member of an organization, you could assign a different entity with this dropdown list.
    5. Finally, you can choose the project directory where the project path will be placed.
    By default QFieldSync chooses the project directory where the currently open project is saved.
    7. Click **Create** and QFieldSync will package your project for the cloud.
    !![Project Settings](../../assets/images/project_properties_settings.png)

*Congratulations!!!
You have successfully created your first project and are now ready to map with QField*

### Opening on QField

_Maya is eager to start mapping and wants to use QField straight away_

!!! Workflow

    1. On your mobile device open the QField Application
    2. Click on **QFieldCloud Projects** and sign in with the same credentials as before.
    !![Welcome](../../assets/images/getting_started_splashscreen.png,250px)
    3. Your project should already be available.
    4. Click on it and download the project.

Now you are good to go and can start mapping.
It will ask you to turn on your location in case you have not done that yet.
Remember that we have set up the tracking layer.

*Maya is very happy, she will use this project very frequently as she loves nature and wants to spend every spare minute that she has outside, like all of the OPENGIS.ch team. We hope that you find this useful and will start to use QField and make use of QFieldCloud.*

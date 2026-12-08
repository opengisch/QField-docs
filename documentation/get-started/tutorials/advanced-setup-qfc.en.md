---
title: Advanced setup
tx_slug: documentation_get-started_tutorials_advanced-setup-qfc
---

# Advanced Setup Guide

## Supported Vector Providers

QFieldCloud officially supports **GeoPackage** and **PostGIS** layers for collaborative offline and online field editing.
Other vector formats supported by QGIS may work for read-only display, but are not officially supported for synchronization.

## Synchronization Process

When working with QFieldCloud, it is important to understand the synchronization process to avoid data loss or overwriting files and deltas.
You can find technical details on the different job types in the [technical documentation section](../../reference/qfieldcloud/jobs.md).
In simple words, three different synchronization activities exist:

- **From QGIS to QFieldCloud:** Uploads a complete new project package and replaces the existing package stored in the cloud.
When working with GeoPackages, the existing GeoPackage in the cloud is replaced with the newly uploaded file.
- **From QFieldCloud to QField:** Downloads the uploaded project package to your mobile device.
QFieldCloud packages the project into a specific format saved in the internal application folder structure.
When working with PostgreSQL databases in offline editing mode, a local GeoPackage is created in the corresponding folder (ensure your [secret](../../reference/qfieldcloud/secrets.md) is configured properly).
- **From QField to QFieldCloud:** Applies changes as deltas after completing data collection.
Deltas reflect only the attribute and geometry changes made in the field.
When uploading or synchronizing with QFieldCloud, only the deltas are applied, so the entire GeoPackage is not replaced.

!![Simple Synchronization Overview](../../assets/images/qfc-advanced-setup-synchronization-process-easy.png,800px)

!!! Tip
    We recommend following these guidelines to avoid synchronization issues or overwritten data:

    1. Do not modify the QGIS project while personnel work simultaneously in QField.
    If you synchronize your desktop version to the cloud, QFieldCloud will overwrite the files.
    If you must work in parallel on your desktop, check the QFieldCloud status and download the most recent data before uploading new file versions from desktop.
    2. Do not change the data structure before synchronizing the latest field edits.
    Adapting the data structure in QGIS before pushing field edits leads to errors if changes from QField have not yet been uploaded.
    3. Use UUIDs as primary keys, especially when working with relations and in teams.
    Synchronization issues often occur due to missing primary keys in datasets.
    Without explicit primary keys, simultaneous editing can cause data loss.

## Working Modes

When configuring a project for QField, choose between different packaging options:

- **Offline editing:** Regardless of whether files are stored in a GeoPackage, database, or other formats, QFieldCloud creates a temporary GeoPackage of all project data.
Changes made to this GeoPackage remain local until synchronized.
Once changes are uploaded or synchronized back to QFieldCloud, only the modifications are applied to the existing cloud file.
We recommend this option to prevent data loss during connection drops.
- **Direct Data Access:** Edits data directly in the PostGIS database.
This option requires a reliable internet connection in the field.
It allows all users to immediately view data changes and use PostGIS-specific configurations (such as triggers and generated fields).

In general, changes become visible to other users once synchronization via QFieldCloud occurs across devices.
If you are working in **Offline Editing** mode a local copy is created, advanced PostGIS operations (such as triggers) will not be available in QField.

Find more information in the [QFieldCloud technical reference](../../reference/qfieldcloud/projects.md).

## Working with GeoPackages

GeoPackages provide a self-contained file format for centralizing field data collected across multiple QField devices.

When configuring layer relations, create a dedicated UUID field and use it as the primary or foreign key.
**Do not** use the default `fid` column for relations, as `fid` values can be reassigned during synchronization and break relational links.
Using a [UUID](https://docs.qgis.org/latest/en/docs/user_manual/expressions/functions_list.html#id549) ensures globally unique identifiers across all offline devices. <!-- markdown-link-check-disable-line -->
Below is a general workflow on how to the synchronization process works.

!!! Workflow

    :material-monitor: Desktop

    1. Create a new project in QGIS.
    2. Create GeoPackage layers and save them in the same folder as your QGIS project.
    3. Set the GeoPackage to **Offline editing** in the QFieldSync plugin settings by navigating to  _Project > Properties > QField_
        !![](../../assets/images/qfield-sync-qfc_config.png)
    4. Upload the project to [QFieldCloud](../tutorials/my-first-project.md#creating-qfieldcloud-project).

    :material-tablet: Fieldwork

    1. Sign in to QFieldCloud and download the project to your device.
    2. Collect and edit data, then upload your changes.

    :material-monitor: Desktop

    1. Download the updated files using QFieldSync (the GeoPackage file will update with the new edits).

!!! Warning
    We do not recommend editing or adding new data directly from QGIS while field work is ongoing.
    Every time QGIS synchronizes the project to QFieldCloud, the entire GeoPackage replaces the cloud version, whereas QField updates only the actual changes.

## PostGIS

Using PostGIS is a good choice if your data must be visible and editable for multiple users.

It requires your database to be publicly accessible, and credentials must be saved unencrypted in the QGIS project file.
Please consider the security implications of these requirements and maintain regular backups.
**Note:** If your PostGIS database is behind a firewall, you have to configure it accordingly to give QFieldCloud access.
See [here](../../reference/qfieldcloud/specs.md#firewall-configuration) how this is done.

Access to the database can be saved and made available for QFieldCloud in two ways:

- **Direct Connection:** Store all information, including credentials, directly inside the QGIS project file.
- **Using a PG Service File:** Use a service file saved as a secret in QFieldCloud.
We highly recommend using a PG Service file for data security.
Read more on PG Service and secrets in the [PG Service documentation](../../how-to/project-setup/pg-service.md).
Below is a general workflow on how to work with PostGIS databases in QField.

!!! Workflow

    :material-monitor: Desktop

    1. Create a new QGIS project.
    2. Add a PostGIS layer, making sure to store credentials in the project or create a PG Service file.
    3. Ensure the PostGIS database connection is publicly accessible via a public IP or domain name (it will not work with `127.0.0.1` or `localhost`).
    4. In the QFieldSync project settings, select your preferred packaging mode.
    5. Upload the project to QFieldCloud.

    :material-web: Browser

    1. Sign into QFieldCloud
    2. Direct to the project and click on **Secrets**.
    3. Add a new secret following the steps [here](../../how-to/project-setup/pg-service.md#configuration-on-qfieldcloud)

    :material-tablet: Fieldwork

    1. Sign in to QFieldCloud and download the project.
    2. Collect data in the field.
    3. Upload or synchronize changes once back online when using **Offline editing**.

    :material-monitor: Project Manager

    1. View all changes directly inside the PostGIS database.

!!! Note
    - When using the packaging option **Direct Database Access**, QField edits data directly in the PostGIS database.
    This option requires a reliable internet connection in the field, but allows all users to view edits immediately and utilize PostGIS setup features (such as triggers and generated fields).
    When using **Offline Editing**, QField works on a local copy of the database in a GeoPackage, which QFieldCloud syncronizes to the original database upon synchronization.
    - We recommend using offline editing to avoid data loss during connection drops.
    Changes become visible to other users only after synchronization occurs across devices.
    Advanced PostGIS operations (such as triggers) are unavailable on local GeoPackage copies in QField.

Find more information in the [QFieldCloud technical reference](../../reference/qfieldcloud/jobs.md).

## Restriction of Project Files

To prevent collaborators from altering project configurations, project administrators can enable file restrictions on QFieldCloud.

!!! Workflow
    1. Open your project in QFieldCloud and navigate to **Settings**.
    2. Enable **Restrict project files**.

!![](../../assets/images/restric_qfc_project_files.png)

Once enabled, only users with **Admin** or **Manager** roles can upload or modify restricted files, while **Editors** can continue pushing dataset changes.

The files that are markes as restricted are the following:

- The primary **QGIS project file** (e.g., `my_project.qgz`)
- The **attachments zip archive** associated with the project (e.g., `my_project_attachments.zip`)
- **QGIS auxiliary data files** that store information like label positions (e.g., `my_project.qgd`)
- **QField style files** (`.qml`) that share the same name as the project file

## Handling Conflicts

When multiple field users synchronize edits to the same project, conflicts can occur if users modify the same feature or enter duplicate values in unique-constrained fields.

On your project's **Settings** page in QFieldCloud, you can configure two conflict-handling behaviors:

- **Overwrite conflicts (default):** Choose whether QFieldCloud automatically resolves concurrent feature edits using the **Last Wins** policy or flags conflicts for manual review by project managers.

!![](../../assets/images/qfc-advanced-settings-overwrite-conflicts.png)

- **Unique constraint delta behavior:** Choose how QFieldCloud handles deltas when a field configured with a **Unique** constraint in QGIS receives a value that already exists in another feature:
    - **Create a conflict (Default):** Flags the delta as a `CONFLICT` for manual resolution, even if **Overwrite conflicts** (*Last Wins*) is enabled.
    - **Let the QGIS default behavior apply:** Allows QGIS to automatically adjust duplicate values on newly created features (such as appending `_1` or incrementing numbers) while letting the underlying data provider validate updates.

!![](../../assets/images/unique_constraint_delta_behavior.png)

Read more on conflict detection and resolution in the [Jobs Technical Documentation](../../reference/qfieldcloud/jobs.md#understanding-conflicts-delta_apply-jobs).

## Activate Email Notifications for QFieldCloud Changes

To receive notifications about activity in your teams and projects, activate the email notification option in QFieldCloud.

!!! Workflow
    1. Navigate to **Settings** on your QFieldCloud landing page.
    2. Navigate to the **Notifications** section.
    3. Customize the notification frequency for your registered email address.

![Synchronize](../../assets/images/frequency_notifications_settings.png)

You can receive notifications for the following events:

- User created
- Organization created or deleted
- Organization membership created or deleted
- Team created or deleted
- Team membership created or deleted
- Project created or deleted
- Project membership created or deleted

Notifications are only sent for actions initiated by other organization members or project collaborators.

## Configuration of Attachment Folders

If your project contains photos, documents, or other attachments, configure your QGIS project to ensure files download to your QField device.

!!! Workflow
    1. In QGIS, navigate to _Project > Properties... > QField_.
    2. Add your folder path under the **Attachments and Directories** section.
    Ensure entered paths are relative to your project file location.

!!! Example
    If you use pictures for symbology stored in a folder named `assets` inside your project home directory, add `assets` to the attachment directories list.

!![](../../assets/images/attachments_and_directories_list.png)

## Connect to a Custom QFieldCloud Server in QField and QFieldSync

QField and QFieldSync connect to the default QFieldCloud service at [app.qfield.cloud](https://app.qfield.cloud/).

Modify the default server address in QField and QFieldSync if using a custom deployment:

!!! Workflow
    1. Open the QFieldCloud login screen in QField or QFieldSync.
    2. Tap or click two times on the **Nyuki** logo (the QFieldCloud logo).
    3. Enter your custom server URL in the revealed server address field (leave empty to revert to `https://app.qfield.cloud/`).

!![Revealing server in QFieldSync](../../assets/images/changing_default_qfieldcloud_server_qfield_sync.png,250px)

!![Revealing server in QField](../../assets/images/changing_default_qfieldcloud_server_qfield.png,250px)

!!! Note
    QField remembers the last entered server URL for future sessions.
    QFieldSync does not support opening the same cloud project across multiple QGIS profiles.
    Use a single QGIS profile for your QFieldCloud projects to prevent synchronization issues.

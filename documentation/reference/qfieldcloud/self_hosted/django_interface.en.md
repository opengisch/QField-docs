---
title: QFieldCloud Django administration
tx_slug: documentation_reference_qfieldcloud_django_administration
---

# How to manage Organizations in QFieldCloud on-premise

## Managing Users

### Adding

!!! Workflow
    1. From the homepage, scroll down to the **Core** section and select **People**.
    2. Click **Add Person**.

        !![](../../../assets/images/self_hosted/managing_organization_django_01.png,800px)

    3. Fill in the required fields, including **Username**, **Password**, **Email address**, and any additional user information.

        !!! Tip
            You can also configure the user's **Timezone** and email notification preferences for project and organization changes.

    4. Click **Save** to add the user. You will be redirected to the **People** page with a confirmation message.

        !![](../../../assets/images/self_hosted/managing_organization_django_02.png,800px)

        !!! Tip
            The **Password** field displays the hashed version of any saved password.
            To change a user's password as a system administrator, replace the field contents with the new plain-text password and save—QFieldCloud hashes it automatically.

### Deleting

!!! Workflow
    1. Under the **Core** section, click **People**.
    2. Select the user by clicking their **Username**.
    3. Click the **Delete** button.

        !![](../../../assets/images/self_hosted/managing_organization_django_03.png,800px)

    4. Review the summary of all related objects that will be deleted, then click **Yes, I'm sure** to confirm.

        !![](../../../assets/images/self_hosted/managing_organization_django_04.png,800px)

    5. You will be redirected to the **People** section with a confirmation message at the top of the page.

        !![](../../../assets/images/self_hosted/managing_organization_django_05.png,800px)

### Generating a Reset Password URL

!!! Workflow
    1. Open the **People** page under the **Core** section.
    2. Click the **Username** of the user who needs a password reset link.
    3. On the user's details page, click **Generate reset password URL**.

        !![](../../../assets/images/self_hosted/managing_organization_django_06.png,800px)

    4. Copy the generated URL and send it to the user so they can reset their password.

        !![](../../../assets/images/self_hosted/managing_organization_django_07.png,800px)

## Managing Organizations

### Adding

!!! Workflow
    1. Click **Organizations** under the **Core** section.
    2. Click **Add Organization**.

        !![](../../../assets/images/self_hosted/managing_organization_django_08.png,800px)

    3. Fill in the organization details, including **Username** (organization name), **Email address** for the administrator, and the **Organization owner** from the dropdown list.

        !![](../../../assets/images/self_hosted/managing_organization_django_09.png,800px)

    4. Click **Save** to create the organization. A confirmation message appears at the top of the page.

### Deleting

!!! Workflow
    1. Click **Organizations** under the **Core** section.
    2. Click the organization's name.

        !![](../../../assets/images/self_hosted/managing_organization_django_10.png,800px)

    3. Click the **Delete** button.

        !![](../../../assets/images/self_hosted/managing_organization_django_11.png,800px)

    4. Review all related objects that will be deleted, then click **Yes, I'm sure**.

        !![](../../../assets/images/self_hosted/managing_organization_django_12.png,800px)

    5. You will be redirected to the **Organizations** section with a confirmation message at the top of the page.

        !![](../../../assets/images/self_hosted/managing_organization_django_13.png,800px)

### Adding Members

!!! Workflow
    1. Open the **Organizations** page and select the target organization.
    2. Open the **Organization members** tab and click **Add another Organization member**.

        !![](../../../assets/images/self_hosted/managing_organization_django_14.png,800px)

    3. Search for the username of the user you want to add.

        !![](../../../assets/images/self_hosted/managing_organization_django_15.png,800px)

    4. Select the user from the search results to add them to the **Organization members** list.
    5. Once all desired members are added, click **Save**.

        !![](../../../assets/images/self_hosted/managing_organization_django_16.png,800px)

    6. You will be redirected to the **Organizations** page with a confirmation message.

### Removing Members

!!! Workflow
    1. Open the **Organizations** page and select the organization from which you want to remove members.
    2. Open the **Organization members** tab.
    3. Click the trash icon next to each user you want to remove.

        !![](../../../assets/images/self_hosted/managing_organization_django_17.png,800px)

    4. Click **Save**.

        !![](../../../assets/images/self_hosted/managing_organization_django_18.png,800px)

    5. You will be redirected to the **Organizations** page with a confirmation message.

### Changing Roles of Members

!!! Workflow
    1. Select the organization where you want to update a member's role.
    2. Open the **Organization members** tab.
    3. In the user's **Role** dropdown, select **Member** or **Admin**.

        !![](../../../assets/images/self_hosted/managing_organization_django_19.png,800px)

    4. Click **Save** to apply the updated organization roles.
    5. You will be redirected to the **Organizations** page with a confirmation message.

### Creating Teams

!!! Workflow
    1. Open **Teams** under the **Core** section.
    2. Click **Add Team**.

        !![](../../../assets/images/self_hosted/managing_organization_django_20.png,800px)

    3. Enter a team name in the **Username** field and select the parent **Team organization**.

        !![](../../../assets/images/self_hosted/managing_organization_django_21.png,800px)

    4. In the **Team members** section, click **Add another Team member**.

        !![](../../../assets/images/self_hosted/managing_organization_django_22.png,800px)

    5. Search for and select the users you want to add (team members must already belong to the team's parent organization).

        !![](../../../assets/images/self_hosted/managing_organization_django_23.png,800px)

    6. Click **Save**.
    7. You will be redirected to the **Teams** section with a confirmation message.

### Deleting Teams

!!! Workflow
    1. Open **Teams** under the **Core** section.
    2. Select the team you want to delete.
    3. Click **Delete**.

        !![](../../../assets/images/self_hosted/managing_organization_django_24.png,800px)

    4. Review all related objects that will be deleted, then click **Yes, I'm sure**.

        !![](../../../assets/images/self_hosted/managing_organization_django_25.png,800px)

    5. You will be redirected to the **Teams** section with a confirmation message.

### Removing Members from a Team

!!! Workflow
    1. Open the team from which you want to remove members.
    2. Click the trash icon next to the users you want to remove.

        !![](../../../assets/images/self_hosted/managing_organization_django_26.png,800px)

    3. Click **Save** to update the team.
    4. You will be redirected to the **Teams** section with a confirmation message.

## Managing Projects

### Creating Projects

You can create organization projects either directly in **QFieldSync** from QGIS Desktop or through the **QFieldCloud Django Admin** interface.

#### Method 1: Creating a Project via QFieldSync

!!! Workflow
    1. In QGIS, open the QFieldSync plugin and open **QFieldCloud Projects Overview**.
    2. Click the **Create New Project** button at the bottom left.

        !![](../../../assets/images/self_hosted/managing_organization_django_37.png,800px)

    3. Review the **Create a new cloud project** introduction screen and click **Next**.

        !![](../../../assets/images/self_hosted/managing_organization_django_38.png,800px)

    4. Enter the **Project name**, select the target **Organization** as the **Owner**, and optionally add a **Description**.

        !![](../../../assets/images/self_hosted/managing_organization_django_39.png,800px)

    5. For **Local Directory**, select an existing local project folder (containing all project datasets with a single `.qgs` or `.qgz` file at its root) or choose an empty folder, then click **Create**.
    6. If you selected an empty folder, copy your QGIS project file (`.qgs`/`.qgz`) and supporting datasets into that folder.
    7. Return to QFieldSync, click **Synchronize**, and push the local files to QFieldCloud.

        !![](../../../assets/images/self_hosted/managing_organization_django_40.png,800px)

    8. In QFieldCloud Django Admin, open **Projects** to inspect the newly created project and its uploaded files.

!!! Note
    The QGIS project must be saved as a `.qgs` or `.qgz` file on disk (database-stored QGIS projects are not supported), and the selected local directory must contain no more than one QGIS project file at its root.

#### Method 2: Creating a Project via QFieldCloud Admin

!!! Workflow
    1. In QFieldCloud Django Admin, open the **Projects** page and click **Add Project**.

        !![](../../../assets/images/self_hosted/managing_organization_django_30.png,800px)

    2. Fill in the project details and select an organization as the **Owner**.
    3. Click **Save** to create the empty cloud project.

        !![](../../../assets/images/self_hosted/managing_organization_django_31.png,800px)

    4. In QGIS, open **QFieldCloud Projects Overview** via QFieldSync.
    5. Select the newly created project and click **Synchronize**.
    6. Choose a local directory path to store the project files and click **Next** / **Ok** to link the folder.

        !![](../../../assets/images/self_hosted/managing_organization_django_34.png,800px)

    7. Open the selected local directory in your file browser and copy your `.qgs`/`.qgz` project file and datasets into it.
    8. Return to QFieldSync and run **Synchronize** to upload the project files to QFieldCloud.

        !![](../../../assets/images/self_hosted/managing_organization_django_35.png,800px)

    9. Once synchronization finishes, inspect the uploaded files on the project page in QFieldCloud Admin.

        !![](../../../assets/images/self_hosted/managing_organization_django_36.png,800px)

### Deleting Projects

!!! Workflow
    1. Open the **Projects** section in QFieldCloud Admin.
    2. Select the project you want to delete and click **Delete**.

        !![](../../../assets/images/self_hosted/managing_organization_django_41.png,800px)

    3. Review all related objects that will be deleted, then click **Yes, I'm sure**.

        !![](../../../assets/images/self_hosted/managing_organization_django_42.png,800px)

### Adding Project Collaborators

!!! Workflow
    1. Open the project in QFieldCloud Admin, switch to the **Project collaborators** tab, and click **Add another Project collaborator**.
    2. Search for the user or team you want to add.
    3. Assign the appropriate [permission role](../../../get-started/tutorials/permissions.md) from the dropdown.

        !![](../../../assets/images/self_hosted/managing_organization_django_43.png,800px)

    4. Click **Save**.
    5. You will be redirected with a confirmation message indicating the collaborators were added.

### Changing Roles of Collaborators

!!! Workflow
    1. Open the project and navigate to the **Project collaborators** tab.
    2. Select the new role for the collaborator from the **Role** dropdown.

        !![](../../../assets/images/self_hosted/managing_organization_django_44.png,800px)

    3. Click **Save**.
    4. You will be redirected to the **Projects** section with a confirmation message.

### Making and Reviewing Changes

!!! Workflow
    1. Open the **Deltas** section under the **Core** pages in QFieldCloud Admin.

        !![](../../../assets/images/self_hosted/managing_organization_django_45.png,800px)

    2. Click a delta entry to inspect its JSON payload and status details.

        !![](../../../assets/images/self_hosted/managing_organization_django_46.png,800px)

    3. In QGIS, use QFieldSync to synchronize the cloud project changes.
    4. Once synchronization completes, verify the downloaded edits in the layer **Attribute Table** and local attachment folders.

### Managing PostGIS Secrets

!!! Workflow
    1. Under **Projects**, select the target project.
    2. Open the **Secrets** tab.

        !![](../../../assets/images/self_hosted/managing_organization_django_47.png,800px)

    3. Click **Add Secret**.

        !![](../../../assets/images/self_hosted/managing_organization_django_48.png,800px)

    4. Enter the secret **Name** in uppercase letters and select `pg_service` from the **Type** dropdown.
    5. Paste the `pg_service` connection definition matching your project's PostGIS layers into the **Value** field.

        !![](../../../assets/images/self_hosted/managing_organization_django_49.png,800px)

    6. Click **Save**.
    7. You will be redirected to the **Secrets** page with a confirmation message.

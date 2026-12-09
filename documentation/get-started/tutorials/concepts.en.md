---
title: Basic concepts
tx_slug: documentation_reference_qfieldcloud_concepts
---

# Basic concepts

## Users

To interact with QFieldCloud you need to be a registered user. Each user can create, modify and delete **projects** and **organizations**.
## Organizations

Organizations are additional accounts that are owned by one personal user.
In an organization, multiple QFieldCloud users can collaborate across projects at once.

- The owner of the organization automatically has administrator rights and manages the billing of the organization (if applicable)
- An organization can have more than one member
- Owners and other administrators can manage member access to the organization's projects and administer the different project settings.
- Any QFieldCloud user can own or participate in one or more organizations.
- Each organization can own one or more projects.

### Organization members

Organization membership allows access to projects within an organization.
Members with **owner** or **admin** role can add other members.

### Organization teams

A team consists of one or more organization members within the organization.
If you have multiple members that always work together, you can add them to one team.
Following, you can add the team as a collaborator to the project, rather than each member, one by one.

- Members with an **owner** or **admin** role can create teams and add them to projects to allow specific permissions to several users at once.
- Teams can be added as collaborators only to projects owned by the same organization.
- Organization members can be part of multiple teams.
- If an organization member is a project collaborator directly or through multiple teams, that organization member has the highest possible role.

## Projects

Projects are the main data container within QFieldCloud.

- Each user can create one or more QFieldCloud projects.
- Each project contains a single `.qgs`/`.qgz` QGIS project file, the geospatial files - GeoPackages, Tiffs, and additional data such as photos, PDFs etc.
- All project data files must be within a single QFieldCloud project.

Read more about [QFieldCloud Projects](../../reference/qfieldcloud/projects.md).

!![](../../assets/images/qfc_roles.svg,800px)

### Project Types

QFieldCloud projects can be assigned one of three project types:

| Project Type                            | Primary Purpose                                                                              | Field Sync / changes | Packaging Jobs | Can be Cloned? |
|:----------------------------------------|:---------------------------------------------------------------------------------------------|:---------------------|:---------------|:---------------|
| **Regular** (`regular`)                 | Active fieldwork projects used for data collection.                                          | ✅ Allowed            | ✅ Allowed      | ✅ Yes          |
| **Template** (`template`)               | Master blueprints used to configure setups once and clone them for new survey campaigns.     | ❌ Blocked            | ❌ Disabled     | ✅ Yes          |
| [**Shared Datasets**](../../how-to/advanced-how-tos/shared-datasets.md) (`shared_datasets`) | Dedicated central project hosting shared base layers and localized datasets across projects. | ❌ Blocked            | ❌ Disabled     | ❌ No           |

#### Regular Project

A regular project is any project which used for the day to day fieldwork.
This is by default the project type you should use if you wish to work in a collaborative environment.
Users can manipulate the data, upload and synchronize as well as copy the project to their desktop devices.

#### Template Project

Projects of type **template** act as read-only projects for field workers while remaining fully editable for administrators:

- **Master Project:** Project administrators can upload files, edit QGIS configurations, and update layers on a template project.
- **Data Protection:** Field workers cannot package projects that are marked as a template.
    Attempting to do so will return an error (`operation_not_allowed_for_template_project`).
- **Cloning Source:** Both **Regular** and **Template** project types can be used as sources for cloning new projects.

!!! Workflow

    1. When creating a project in **QFieldSync**, change the project type to **Template** if you want it to be used as a template.

    !![](../../assets/images/qfs_project_type_selection.png)

    To designate a project as a template (when already exist in QFieldCloud), navigate to the project's **Settings** section and change the **Project Type** dropdown to **Template**.

    !![](../../assets/images/qfc_project_type_selection.png, 800px)

#### Shared Datasets Project

If you repeatedly use the same layers in multiple projects across your organization, you may want to consider using [shared datasets](../../how-to/advanced-how-tos/shared-datasets.md).
These are projects that act as a separate project to which the shared datasets are uploaded.
Despite being visible in your QGIS project, they are not part of the synchronization.

### Project collaborators

Project collaborators correspond to the users that have access to QField projects.

- One project may have multiple collaborators.
- Collaborators can have the roles **Admin**, **Manager**, **Editor**, **Reporter**, and **Reader**.
- Only users with the roles of **Admin** and **Manager** can add more users as collaborators to the project.
- If the project is owned by an organization, whole **teams** (e.g. `@organization/team`) can also be added as collaborators.

Read more about [collaborator roles](../../get-started/tutorials/permissions.md) and their specific permissions.

### Adding collaborators to a project

In order to add users to your projects, they need to be part of your organization.
You can add collaborators to your projects under app.qfield.cloud in the corresponding project page.

!!! Workflow

    1. Direct to the *project overview page* > *collaborator*
    2. Add the desired user or teams.

    !![](../../assets/images/qfc_batch_add_collaborators.png)

    **Note:**
    You can add up to 20 users/teams at once.
    Collaborators must first be a Member of the Organization.

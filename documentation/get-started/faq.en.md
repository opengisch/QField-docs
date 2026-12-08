---
title: FAQ
tx_slug: documentation_get-started_faq
---

# Frequently Asked Questions

## Configuration questions in QField

??? help "How do I fix issues with missing or broken layers after syncing?"

    Ensure all layers are stored in the same local project folder before uploading.
    Convert all layers to GeoPackage format and use relative paths.

??? help "What should I do if my project fails to package or synchronize?"

    - Check for invalid geometries using the “Fix Geometries” tool in QGIS.
    - Avoid absolute paths in your project.
    - Make sure you’re using the latest versions of QGIS, QField, and QFieldSync.

??? help "How do I handle attachments and images?"

    Use a folder inside the project folder or the default "DCIM" folder for images.
    To save space or more quick synchronizations, set a maximum picture size (e.g., 800px).
    Attachments should be referenced by relative paths.

??? help "How do I record heights or my location coordinates in QField?"
    Activate “Coordinate cursor locked to position” and use expressions like z(@position_coordinate) or z(@gnss_coordinate) (if you are using an external GNSS device) for height in this [section](../reference/expression_variables.md) a list with more variables available.
    If you are using your internal device use "position_"
    If you are using an external GNSS device use "gnss_"

## General

??? help "How many versions of a file are stored on QFieldCloud?"

    How many versions of a file are stored on QFieldCloud?
    The number of stored file versions depends on the account type. 3 versions are stored for COMMUNITY account, and 10 (by default, but can be changed at any quantity) for other account types.

??? help "How can I delete old file versions?"

    How can I delete old file versions?
    You can delete old versions of a file, except for the latest version, from QFieldSync or the QFieldCloud web interface. When you remove a version, all previous versions are also removed.

??? help "Which browsers are supported by QFieldCloud?"

    Which browsers are supported by QFieldCloud?
    We try to ensure compatibility with recent (up to one year old) versions of Firefox, Chromium-based browsers (e.g. Chrome and Edge) and Safari.

??? help "Is there a maximum duration that an action can take on QFieldCloud?"

    Is there a maximum duration that an action can take on QFieldCloud?
    QFieldCloud jobs should finish in 10 minutes, otherwise they are terminated. If you have special needs you can [contact us](mailto:info@opengis.ch) to find an ad hoc solution.

??? help "I have a question about QField or QFieldCloud. Who can I ask?"

    I have a question about QField or QFieldCloud. Who can I ask?
    We have a [discussion platform](https://community.qfield.org/) to connect with other members of our community. If you need professional support please [contact us](mailto:sales@qfield.cloud).

## Billing

??? help "What is the difference between the **"Flex-"** and the **"Flat"** plan?"

    - The **Flat plan** lets you choose a specific number of members that can be part of your organization at once.
    Each member will be charged on a monthly basis, despite being active or inactive.
    Additionally, you will receive 1 GB of storage per added member.
    - The **Flex Plan** lets add as many members to your organization as you want, but you only pay for those who are active during a monthly period.
    Unlike the **Flat plan** you get 1 GB of storage only.

??? help "What is the difference between "metered" and "licensed" users on my invoice?"

    A **metered user** is billed upon activity.
    When subscribing to a flex plan, the monthly invoice will depend on the number of metered users.
    By default one user will be charged, despite of activity or not.
    As soon as ["job"](../reference/qfieldcloud/jobs.md#job-types) is executed by another user it will be counted as an active user and added to the metered number.
    The metered users are always billed retrospectively (e.g. in February, you will be billed for the metered user from January).

??? help "Why am I still being invoiced? I cancelled my subscription already."

    In QFieldCloud there are two billing pages.
    One for your personal account and one for your organization(s).
    Make sure that you cancel all subscriptions, if you do not wish to use them anymore.
    Otherwise, you will continue to be invoiced monthly.

??? help "Is it possible to pay by invoice on a monthly basis?"

    No, unfortunately, we only offer invoice for an annual subscription with a one-off administration fee.
    Please reach out to sales@qfield.cloud if you wish to pay by invoice.

??? help "Can I log in to the same account on multiple devices?"

    No, an account session can only be active on one device at a time.
    This means a single user account (for example, `ninja_001`) can only be logged into the QField mobile application on one device.
    If `ninja_001` tries to log in on a second device, the first device will automatically be logged out, and only the newest login will remain active.

    If you need multiple people working concurrently on a single project (e.g., `survey_001`), you must subscribe to an **Organization Plan**.
    This allows you to have distinct accounts for each team member (e.g., `ninja_001`, `ninja_002`, `ninja_00n`).
    A user with administrative rights can add, remove, or change the permissions of these users within the Organization and its projects.

??? help "Can the invoices be sent to an alternative mail?"

    No, the invoices will appear in the billing section of your QFieldCloud account.
    If your financial staff requires a copy of the invoice, please send them a PDF of the invoice provided to you.

??? help "Please change my billing details to the new address"

    You can easily update your billing details under your personal **Settings** page in QFieldCloud.
    We cannot update your billing details.

You can find more plans and service related questions in the [QFieldCloud FAQ](https://qfield.cloud/faq) page.

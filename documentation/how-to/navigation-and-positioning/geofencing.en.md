---
title: Geofencing
tx_slug: documentation_how-to_geofencing
---

# Geofencing

QField includes built-in geofencing functionality to alert or inform field users in real time when their GNSS position enters or exits areas defined by a polygon layer.
You can customize visual, audio, and vibration feedback, filter active zones dynamically using QGIS expressions, and block feature digitizing while an alert is active.

Configure geofenced boundaries and alert rules in QGIS using the **QFieldSync** plugin.

## Geofencing Settings
:material-monitor: Project Manager

Open _Project > Properties... > QField_ and scroll to the **Geofencing** group box to configure the following parameters:

!![Geofencing settings in QFieldSync](../../assets/images/geofencing-settings.png)

- **Geofencing areas layer:** Select any polygon vector layer in your project to define the geofenced boundaries.
- **Geofencing areas filter *(optional)*:** Enter a QGIS filter expression to dynamically control which polygon features act as active geofences (for example, filtering zones by attribute status or by the logged-in `@cloud_username`).
- **Geofencing behavior:** Choose how QField reacts when a user's position crosses geofence boundaries:
    - **Alert users when inside an area:** Triggers an active alert (`Position has trespassed into "<area>"`) whenever the user's position enters any polygon in the geofencing layer.
    - **Alert users when outside all areas:** Triggers an active alert (`Position outside areas` or `Position outside areas after leaving "<area>"`) whenever the user's position falls outside all active geofencing polygons.
    - **Inform users when entering and leaving an area:** Displays informational notifications (`Position entered into "<area>"` and `Position left from "<area>"`) upon crossing boundaries without triggering an alert state.
- **Geofencing audio feedback:** Choose the sound feedback played on the mobile device:
    - **No audio feedback:** Mutes all geofencing audio alerts and voice announcements.
    - **Simple audio alarm:** Plays an audible alarm tone whenever an active alert is triggered (*Alert users when inside an area* or *Alert users when outside all areas*):

     <audio controls preload="none" src="/assets/audios/geofencing_alarm.wav"></audio><!-- markdown-link-check-disable-line -->

    - **Speech-driven area display name feedback *(Default)*:** Uses device text-to-speech to read aloud the transition message and the specific area's display name for both alerts and informational transitions.

    !![Geofencing audio feedback options](../../assets/images/geofencing-settings-audiofeedback.png)

- **Prevent digitizing when alerting:** Hides the digitizing toolbar in QField whenever an alert is active so users cannot add or edit features inside restricted areas (or outside permitted work zones).
- **Provide vibration feedback on supported devices:** Triggers haptic vibration on compatible mobile devices (a longer 1-second vibration when an alert triggers, and a shorter 0.5-second vibration for informational enter/leave notifications). Uncheck to disable vibration completely.

!!! Tip
    **Set a Descriptive Layer Display Name**

    Both the on-screen toast notifications and **Speech-driven area display name feedback** use the geofencing polygon layer's **Display Name** to identify each zone. In QGIS, open _Vector Layer Properties... > Display_ on your geofencing layer and select a meaningful name field or expression (such as `"zone_name"`) so field users hear and see clear area names instead of numeric IDs.

## Defining Geofenced Areas

!!! Workflow
    1. In QGIS, navigate to _Project > Properties..._ and select the **QField** tab.
    2. Enable the **Geofencing** checkbox.
    3. Select the polygon layer to use under **Geofencing areas layer**.
    4. Choose the desired rule under **Geofencing behavior**.
    5. Select your preferred **Geofencing audio feedback** mode and toggle **Provide vibration feedback on supported devices** as needed.
    6. (Optional) Check **Prevent digitizing when alerting** to block feature collection while an alert is active (either inside restricted zones or outside designated work areas, depending on the chosen behavior).
    7. Click **OK**, save your project, and package or synchronize it to QField.

    !![](../../assets/images/geofencing-setting-areas-layer.png)

See the [Fieldwork Geofencing section](../../fieldwork/data-collection/digitize.md#geofencing) for how alerts behave on the mobile device in QField.

## Filtering Geofenced Areas by Expression

Use **Geofencing areas filter** to restrict which polygons act as active geofences based on feature attributes, dates, or [QFieldCloud expression variables](../../reference/expression_variables.md#qfieldcloud-variables). This is especially useful when assigning dedicated work zones or restricted zones per surveyor or team.

!!! Workflow
    1. In QGIS, navigate to _Project > Properties... > QField_ and enable **Geofencing**.
    2. Select your polygon layer under **Geofencing areas layer** to enable the filter input.
    3. In **Geofencing areas filter**, type a filter expression or click the **Expression Dialog** button ($\varepsilon$) to build one:
        - **Example 1 (Exempting authorized QFieldCloud users from restricted zones):**
          ```sql
          NOT array_contains(string_to_array("allowed_users"), @cloud_username)
          ```
          *Polygons where the logged-in user is listed in `"allowed_users"` are excluded from triggering trespass alerts.*
        - **Example 2 (Restricting surveyors to their assigned work zone):** Pair **Alert users when outside all areas** with:
          ```sql
          "assigned_surveyor" = @cloud_username
          ```
          *Each user is alerted—and optionally blocked from digitizing—if they step outside their own assigned polygon.*
    4. Click **OK**, save the project, and synchronize or transfer the updated project to QField.

!![Filtering geofenced areas using an expression](../../assets/images/geofencing-filter-expression.png)

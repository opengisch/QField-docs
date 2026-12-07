---
title: Geofencing
tx_slug: documentation_how-to_geofencing
---

# Geofencing

QField includes built-in geofencing functionality to alert or inform users when their GNSS location enters or exits predefined polygon boundary areas.
You can also prohibit feature digitizing when a geofencing alert is active.
Configure geofenced boundaries in QGIS using QFieldSync.

## Alert settings

You can specify the alert settings according to your needs.

!![](../../assets/images/geofencing-settings.png)

- **Geofencing areas layer:** Choose any polygon layer to act as geofence.
- **Geofencing areas filter:(optional)** Set an expression to define specifically which area should act as a geofence and to whom
- **Geofencing behavior:** You can specify whether you want the alert to trigger upon entering or exiting the areas.
There exist to options by default:
     - **Alert users when inside an area**: Whenever a user is entering one of the areas that define the geofenced area, the user will get a notification at the bottom of the screen.
     - **Alert users when outside all areas**: Whenever a user is stepping outside the area that define the geofenced area, the user will get a notification at the bottom
     - **Inform users when entering and leaving areas**: A combination of the two other options.
- **Geofencing audio feedback:**
     - **No audio feedback:** This option excludes any audio alert when entering or exiting geofenced areas.
     - **Simple audio feedback:** This option will cause your phone to give off an alarm sound (like a typical alarm on any phone).
     - **Speech-driven area display name feedback:** This option will result in the triggering of a voice indicating that either **"Position entered ..."** or **"Position has trespassed into..."**, depening on which geofencing behavior was you chose.

!![](../../assets/images/geofencing-settings-audiofeedback.png)
- **Prevent digitizing when alerting:** You can specify whether you want the user to edit within or outside of the geofence
- **Provide vibration feedback on supported devices:** If your device allows for audiofeedback, your phone will vibrate when entering or exiting the geofenced area.

## Defining Geofenced Areas

!!! Workflow

     1. *Project* > *Project Properties* and switch to the **QField section**.
     2. Check the checkbox where it says **Geofencing**.
     3. Select the polygon layer that you wish to use as a **Fence**.
     4. Select further the geofencing behaviour.

    !![](../../assets/images/geofencing-settings.png)

     5. Check the checkbox if you do not want the users to add new features within (1st option) or outside (2nd option) of the selected area.

You can see [here](../../fieldwork/data-collection/digitize.md#geofencing) how it looks in QField.

## Define filter geofenced areas by expression

It is possible to use expressions to define specific areas where users are or are not allowed to edit.
This is particularly useful when working across teams and in a collaborative environment.

!!! Workflow

     1. Direct to _Project > Properties_ and switch to the **QField section**.
     2. Check the checkbox where it says **Geofencing**.
     3. Choose the layer that acts as a geofence.
     4. In the **Geofencing areas filter** open the **Field Calculator** and add your expression as shown in the example.
     **Example:** In this example only the users listed under the field, "allowed users" are exempted from the geofencing behavior.

     !![](../../assets/images/geofencing-settings.png)
     5. Click **OK** to apply the changes and **Synchronize** or update the Project file on your target device.

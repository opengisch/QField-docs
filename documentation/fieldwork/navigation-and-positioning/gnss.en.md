---
title: All about GPS, GNSS and NTRIP
tx_slug: documentation_fieldwork_gnss
---

# Positioning (GNSS)

QField can show your live position using several sources:

- Either by using the internal GNSS (Global Navigation Satellite System, like GPS, GLONASS, Galileo or Beidou) of your mobile device (typically 5 m accuracy) or
- Through an external antenna using NMEA streams over Bluetooth, TCP, or UDP connection. (typically 1.5 m accuracy) or
- Through an external antenna connected to an additional NTRIP service (down to cm accuracy)

!!! Tip

    Depending on your technical domain, it is advisable to make use of an external antenna, given that the known limitation of a mobile device is around 5 meters.
    Furthermore, an external antenna is also able to measure the altitude next to the current 2D position on the earth surface.

## Visualization

When positioning is enabled, your position will be shown in blue on the map.
Your location is represented by a <span style="color:blue"> :material-circle:</span> when you are not moving and by an <span style="color:blue"> :material-arrow-up:</span> indicating your movement direction if you are moving.
The blue beam indicates the current orientation of your device if the device has a built-in magnetic compass.
A shaded circle around your current position indicates the precision as reported by the GPS in use.
!![Position enabled](../../assets/images/position_icon.png,250px)

## Positioning settings

!!! Workflow
    **Accessing the Positioning Settings**

    1. Open the **Side Dashboard** and click on the **3-dotted menu**
    2. Tap on **Settings** and switch to the *Positioning* tab

The following settings are available in QField settings' positioning tab.

- **[Enable NTRIP Corrections](#enable-ntrip-corrections):** QField can act as an RTK Client if you have the essential credentials to connect to your service.
- **Show position information:** If you want to see your location coordinates on the map canvas, you can enable this option.
- **Behavior when locked to position:** This setting allows you to set the preferred way of orienting the map canvas, when positioning is enabled:
    - <u>Follow position only:</u> The map canvas will stay as it is.
    - <u>Follow position and compass orientation:</u> The map canvas will rotate in such a way that your compass always points towards the top of your screen.
    - <u>Follow position and your movement direction:</u> The map will always rotate in the way of your movement direction.
- **Measure M Values:** If your layer contains an **M** Dimension, you can collect information on:
    - <u>Timestamp</u>
    - <u>Ground Speed</u>
    - <u>Bearing</u>
    - <u>Horizontal and Vertical Accuracy</u>
    - <u>PDOP,HDOP and VDOP</u>
- **Activate accuracy indicator:** When you activate this option, you can only take measurements when your set accuracy requirement has met.
The accuracy is indicated by a <span style="color:red"> :material-circle:</span>, <span style="color:orange"> :material-circle:</span> or <span style="color:green"> :material-circle:</span> on top of your crosshair.
!![](../../assets/images/gnss_accuracy_threshold_status.png, 200px)
- **Enable averaged positioning requirement:** You can average your position when enabling this option.
This means, that you define how many times you have to add a point before it is saved.
![type:video](../../assets/videos/positioning-averaged.mp4)
- **Antenna Correction:** If you are working with an antenna, you can add the height and QField will automatically subtract that value.
- **Vertical Grid Shift:** You can correct for the altitude if you have been given a vertical grid shift file so that QField can calculate the orthometric height.
[here](../../how-to/navigation-and-positioning/gnss.md#altitude-correction-vertical-grid-shift)

!!! Note
    If **Enable accuracy requirement** is activated, QField blocks collecting new vertices while the coordinate cursor is locked to your GNSS position and the reported accuracy is poor (red).

## Using an external GNSS receiver

QField supports connecting to external GNSS positioning receivers via NMEA streams over Bluetooth, TCP, UDP, or serial port connections.

Under the **Positioning Settings**, you are able to manage and switch between your internal and saved external GNSS devices.

!![](../../assets/images/saved-gnss-devices.png)

The breakdown of connection types by platform:

|             | :material-android: Android | :material-apple: iOS | :material-microsoft-windows: Windows | :material-linux: Linux | :material-apple: MacOS |
|-------------|----------------------------|----------------------|--------------------------------------|------------------------|------------------------|
| Bluetooth   | :material-check:           | :material-check:     |                                      | :material-check:       | :material-check:       |
| TCP         | :material-check:           | :material-check:     | :material-check:                     | :material-check:       | :material-check:       |
| UDP         | :material-check:           | :material-check:     | :material-check:                     | :material-check:       | :material-check:       |
| Serial port | :material-check:           |                      | :material-check:                     | :material-check:       | :material-check:       |

*(\*) Bluetooth support on Windows operates through the virtual serial (COM) port automatically created by the operating system when paired with a Bluetooth GNSS device.*

Supported NMEA sentences include `GGA`, `RMC`, `GSA`, `GSV`, `GST`, `VTG`, `HDG`, and `HDT`.

!!! Note
    Ensure no other application (such as a third-party mock location provider) is simultaneously connected to the same receiver stream.

### External receiver log

If you have selected an external receiver as the positioning device, you will find a switch `Log NMEA sentences from device to file`.
If this is activated, all NMEA sentences coming from external positioning devices will be logged to a file.

The logs will be placed in **[[App Directory](../../fieldwork/general/storage.md#5-qfield-app-directory)]/QField/logs**.

!![](../../assets/images/external_receiver_log.png,250px)

!!! Note
    Disable NMEA logging once troubleshooting is complete so log files do not fill up your device storage.

## Enable NTRIP corrections

If you have access to an RTK correction service, QField can act as a in-built NTRIP client and stream RTCM corrections directly to your external GNSS receiver.

!!! Workflow
    **Connecting to an NTRIP Caster**

    1. Open the **Side Dashboard** and tap on the **3-dotted-menu (:)**

    2. Tap on **Settings** and change to the **Positioning** section.

    3. Click on **add** and pair with your external GNSS receiver

    4. Select it as your active positioning device.

    5. Toggle the **Enable NTRIP** switch on.

        !![](../../assets/images/GNSS_NTRIP_configuration.png, 300px)

    6. Tap the **:octicons-sliders-24:** button next to the NTRIP switch to open the NTRIP configuration dialog.
    7. Select an existing preset or use **Default server**, then enter your NTRIP caster address, port, credentials, and mountpoint.

        !![NTRIP Settings](../../assets/images/GNSS_NTRIP_configuration_settings.png, 300px)

    5. Close the dialog to apply the settings and verify that the status label under **Enable NTRIP** reports `Connected to default server` (or `Connected to '<Preset Name>'`), accompanied by incoming and outgoing data transfer indicators.

        !![RTK connected](../../assets/images/GNSS_NTRIP_configuration_inuse.png, 300px)

    **Note:** Enabling **Show position information** lets you confirm your live RTK fix quality (such as `Fixed RTK` or `Float RTK`) directly on the map canvas.

### Managing NTRIP presets

If you work across multiple regions, base stations, or RTK networks, you can save multiple **NTRIP presets** in QField and switch between them without re-entering server credentials in the field.

!!! Workflow
    1. Open the **Side Dashboard** and tap on the **3-dotted-menu (:)**

    2. Tap on **Settings** and change to the **Positioning** section.

    3. Tap the **:octicons-sliders-24:** button next to **Enable NTRIP**.
    2. At the top of the NTRIP settings dialog, manage your saved servers under **Preset**:
        - **Add a new preset:** Tap the **Add (`+`)** button in the top-right corner, enter a unique name in the **Add Preset** dialog, and tap **OK**. Fill in the caster host, port, username, password, and mountpoint for the new preset.
        - **Switch between presets:** Open the **Preset** combobox and select the server you want to use.
        QField automatically saves any edits made to the previous preset before loading the selected one.
        - **Rename a preset:** Select a custom preset in the combobox, tap the **Rename** (:material-pencil:) button next to it, enter a new unique name, and tap **OK**.
        - **Remove a preset:** Select a custom preset in the combobox, tap the **Remove** (:material-delete:) button, and confirm deletion.
    3. Close the dialog to save your changes and connect using the selected preset.

!![Managing multiple NTRIP presets in QField](../../assets/images/gnss_ntrip_presets.png, 300px)

!!! Note
    - Edits to host, port, credentials, or mountpoints are automatically saved to the active preset whenever you switch presets or close the NTRIP settings dialog.
    - Preset names must be unique and cannot be blank.
    - The built-in **Default server** preset (first entry in the list) can be edited at any time, but cannot be renamed or removed.

## Antenna height compensation

Define the height of your survey antenna pole in *Settings > Positioning*.
QField automatically subtracts this height from all GNSS altitude measurements.

## Altitude correction / vertical grid shift

Correct ellipsoidal GNSS heights to orthometric heights using vertical grid shift files.

Copy your **vertical grid shift files** into **[[App Directory]](../../fieldwork/general/storage.md#5-qfield-app-directory)/QField/proj**. Once placed there, the files appear in *Settings > Positioning* under the **Vertical grid shift in use** dropdown menu.

Supported grid formats include:

- GeoTIFF (`.tif`, `.tiff`)
- NOAA Vertical Datum (`.gtx`)
- NTv2 Datum Grid Shift (`.gsb`)
- Natural Resources Canada's Geoid (`.byn`)

!!! Workflow
    1. Copy the vertical grid shift file into `[App Directory]/QField/proj` on your device.
    2. Open the **Side Dashboard**, tap the **3-dotted menu (⋮)**, and navigate to *Settings > Positioning*.
    3. Select your grid file under **Vertical grid shift in use**.

        !![](../../assets/images/vertical_grid_selection_in_qfield_settings.png,450px)

    4. Enable your GNSS receiver so QField centers on your live position once a fix is acquired.
    5. Switch to **Digitize Mode** and tap the **Position** button to lock the crosshair to your GNSS location.

        ![type:video](../../assets/videos/gnss_use.mp4)

    6. Long-press the **Position** button to open the **Positioning Menu** and toggle **Show position information** to display live coordinates (reprojected to your project CRS) and accuracy metrics.

        !![](../../assets/images/positioning-menu.png,700px)

    !!! Note
        If you see WGS 84 latitude/longitude values instead of coordinates in your project CRS, your receiver likely has not acquired a valid satellite fix yet.

## Positioning variables

Capture internal or external GNSS sensor metadata automatically in feature attributes using QField expression variables.
Refer to the [QGIS GNSS Configuration Guide](../../how-to/navigation-and-positioning/gnss.md#positioning-variables) to set up positioning variables in your attribute forms.

## Mock location
:material-tablet: Fieldwork

On Android, you can feed external positioning streams into QField via a third-party mock location app such as [Android NTRIP Client](https://play.google.com/store/apps/details?id=com.lefebure.ntripclient).
To use this workflow, first [enable mock locations in Android Developer Options](https://www.youtube.com/watch?v=v1eRHmMiRJQ).<!-- markdown-link-check-disable-line -->

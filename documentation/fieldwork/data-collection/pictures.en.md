---
title: Camera interface
tx_slug: documentation_fieldwork_pictures
---

# Use attachment

You can take **photos**, **videos** and even record **sound clips** if your layer contains such a field.
You can also add **PDFs** or other **documents**.
It is necessary to configure the attachment field prior to fieldwork.
See [here](../../how-to/project-setup/pictures.md#widget-configuration) how this is done.

!![Attachments](../../assets/images/attachments.png, 800px)

## In-app camera interface

When taking pictures within an attachment widget inside QField, the built-in camera interface provides several live toggles and post-capture editing tools:

!![QField Camera Controls](../../assets/images/qfield_camera_options.png)

1. **Camera Switch (:material-Camera-Switch:):** Switch between the front-facing and rear-facing camera lenses on your device.
2. **Resolution & Aspect Ratio(:material-chart-ppf:):** Adjust the photo resolution and frame dimensions to manage your file sizes and image layouts.
3. **Live Image Stamping (:material-alphabetical:):** You can add some customized title or information to your photo using this option.
    By default, the text adds the date, time, latitude, longitude, altitude, ground speed, and heading orientation in degrees
    (you can configure the [stamp with expressions](../../how-to/project-setup/pictures.md#image-stamping)).
4. **Location Metadata (EXIF) (:material-map-marker:):** Toggle whether geographic metadata is baked directly into the background of the image file structure itself.
5. **Composition Grid (:material-grid:):** Displays a rule-of-thirds grid line layout on the screen to help frame, align, and capture better photos in the field.

### Photo preview & quick editing
Once a photo is captured, a preview screen allows you to inspect and manually adjust the image before saving it to your project.
A floating toolbar above the capture button offers the following quick edits:

- **Rotate Counter-Clockwise (:material-rotate-left:):** Rotates the photo 90° to the left.
- **Mirror /  (:material-flip-horizontal:):** Flips the photo horizontally.
- **Rotate Clockwise (:material-rotate-right:):** Rotates the photo 90° to the right.

Any rotation or reflection applied during preview is permanently applied to the final saved JPEG image alongside any active image stamps or EXIF metadata.

![type:video](../../assets/videos/rotate_camera.mp4)

## Drawing and sketching

### Sketching

QField has an in-app drawing and sketching functionality enabling you to directly sketch over and annotate images captured while in the field as well as drawing on top of a blank canvas or over a template.

![type:video](../../assets/videos/drawing-sketch-feature2.mp4)

### Using templates

On top of annotating captured images, QField supports drawing from image templates.

!!! Workflow

    1. Open the **Side Dashboard** (:material-menu:) and enable the **Digitize Mode** (<span style="color:lightgreen">:material-pencil:</span>).
    2. Add a new feature or identify an existing one.
    3. Open your attribute form.
    2. Direct to the photo field.
    3. Tap on :material-dots-vertical: next to :material-camera:.
    4. Select **Draw a sketch**
    !![picture path](../../assets/images/drawing_templates.png)
    If you have pre-configured templates added to your projects they will show up here.

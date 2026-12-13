**Object Settings** in the Segment Display Pro N-panel apply to the active Segment Display object, not to every display in the scene. For add-on-wide settings, see [Preferences](prefs_and_settings.md).

## Time Synchronization

Time Synchronization syncs the Clock and Timer display values to Blender’s timeline, matching the add-on’s FPS with the scene FPS so the displayed time updates accurately as the animation plays.
In **Object Settings**, set **Addon Frame Rate** to match your scene’s frame rate.

The **Clock Start Frame** and **Timer Start Frame** options set the starting frame for their respective auto animations. Their timing depends on the scene FPS and the add-on’s internal FPS. See the [Time page](in_cat_time.md#general-overview) for more details.

!!! info
     These options only work correctly with whole-number frame rates (e.g., 24, 25, 30, 60). Decimal frame rates such as 23.98 or 29.97 will produce slightly inaccurate results due to mathematical limitations.

!!! warning "Frame rate is set per object"
    Set **Addon Frame Rate** separately on every Segment Display object that uses Clock or Timer. Match each object’s setting to the scene’s frame rate. Changing it on one display does not update the others.

<div class="grid" markdown>

<figure markdown>
  ![Addon FPS](assets/images/object_settings/v1.0.0/set_fps_addon.png){ width="400" }
  <figcaption>Addon FPS</figcaption>
</figure>

<figure markdown>
  ![Scene FPS](assets/images/object_settings/v1.0.0/set_fps_blender.png){ width="400" }
  <figcaption>Scene FPS</figcaption>
</figure>

</div>


<figure markdown>
  ![Viewport snap guides](assets/images/viewport_overlays/v1.0.0/_snap_guides_header.jpg){ width="500" }
  <figcaption></figcaption>
</figure>

<!-- ![Viewport Page Header](assets/images/viewport_overlays/v1.0.0/_snap_guides_header.jpg){ align=right width="400" } -->

In complex 3D scenes, constantly switching between viewport shading modes to check your segment display can slow you down. Real LED panels are visible from across a room, but in Blender's Solid viewport mode, material-based effects like emission aren't rendered. SegDisp Pro includes viewport utilities that let you preview your display without leaving Solid mode, so you don't have to switch to Material or Rendered mode just to see your results, keeping performance smooth even in busy scenes. Additional overlays let you visualize inactive segments for easier layout and snap-align your display to other objects. This section covers all viewport and overlay inputs across two groups: Solid Viewport Preview and Overlay helpers.



## Viewport | Solid Preview

![Viewport UI](assets/images/viewport_overlays/v1.0.0/viewport_ui.png){ align=right width="280" }

![Blender Viewport Shading Panel](assets/images/viewport_overlays/v1.0.0/view_blender_shading_panel.png){ align=right width="280" }

<figure class="img-hover" markdown>

  ![Solid Viewport Preview disabled](assets/images/viewport_overlays/v1.0.0/view_solid_view_off.png){ width="600" }

  ![Solid Viewport Preview enabled](assets/images/viewport_overlays/v1.0.0/view_solid_view_on.png){ .hover-img width="600" aria-hidden="true" }

</figure>

**[1] Solid Viewport Preview:** Allows the display results to be shown in Blender's "Solid" viewport shading mode by switching the Object Color Type to Attribute/Vertex. Useful when working in busy scenes where switching to Material or Rendered view would impact performance. 

**[2] Led Color / Base Color:** Sets the temporary vertex colors used for LED (active) segments and the Display Base, respectively, in Solid viewport mode.

!!! warning wrap "Solid Viewport Preview operates at the Blender level, outside the add-on itself."
    Enabling it switches the Object Color Type to Attribute/Vertex across the entire scene — not just for the segment display object. As a result, all other objects in your scene will also adopt this color method, which may alter their appearance in Solid viewport mode. Use this option only as a temporary result checker.

!!! info wrap
    If you switch the Object Color Type to Attribute manually from the Blender > Viewport Shading panel, the vertex color on the segment display object may not appear. This is because the Solid Viewport Preview button has not been toggled.

See the [Troubleshooting page](troubleshooting.md#viewport-solid-color-preview) for the Solid Viewport Preview



## Viewport | Overlays {: .clear }

![Viewport Overlay Ghosts](assets/images/viewport_overlays/v1.0.0/viewport_ghosts.png){ align=right width="280" }

### Ghost Segments

**[3]** Toggles the visibility of inactive segments to help determine digit boundaries when "Display Base" is not enabled. 

!!! info wrap "Ghost segments are not visible in final renders."

### Snap Guides {: .clear}

![Blender Snap Options](assets/images/viewport_overlays/v1.0.0/blender_snap_options.png){ align=right width="280" }

**[4]** Displays alignment guidelines when 3D viewport Snap is enabled, helping you align the segment display object with other scene items.

!!! info wrap "Snap Guides"
    Snap Guides are optimized for use with the **Highlighted Snap Target** set to **Vertex** and **Edge**. Additionally, the Highlighted Snap Base must be set to **Center**, **Median**, or **Active** from the Blender Snap menu.

<figure class="img-auto" markdown>

  ![Viewport Snap Guides](assets/images/viewport_overlays/v1.0.0/_snap_guides_header.jpg){ width="500" }

</figure>

!!! warning wrap "Blender Limitation"
    Snap Guides use wireframe geometry, which Blender does not display when the viewport Object Color Type is set to Attribute/Vertex. Because Solid Viewport Preview requires this mode, both features cannot be active at the same time.

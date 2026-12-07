# Exploded assembly renders

Use the released **CX4150a** manual as a reference for the legacy 4U parts key and the rack ear and handle callout. Use an approved render from the same chassis family as the camera reference. Keep the model-specific parts and check the result against the released page at print size.

## Solid Edge setup

- Use Solid Edge 2020 and Explode, Render, Animate (ERA) for manual views. Use the empty chassis assembly for chassis-only views and the populated `_INT-MIN` assembly for procedures that need installed components.
- Use the parts' original colours for exploded overviews. Hide unneeded components, reference geometry, and loose fasteners. Check that the lid, front parts, chassis wrap, and removable tray are visible and identifiable, along with any model-specific parts in the key.
- Use the same general angle as the approved image. The older CX3701, CX3702, CX4712, and CX4713 assemblies lack saved views for their manual exports, so match the reference image by eye. Separate parts along their removal directions with enough clearance to identify them at print size.
- Verify model occurrence names and positions before posing. On the 4U CXRE parts, 402 and 404 are ears and 403 and 405 are pull handles. Each handle sits against the chassis wall, with its matching ear outside it. Show both pairs in the exploded overview. The rack ear installation procedure has its own pose and fastener callouts.
- Use the workstation's local `scripts/solidedge/era_steps.py` to preview a step, and `--pose` with `capture_view.py` when the camera needs hand framing. Review the pose before the final 9000 px-wide export. Verify that temporary visibility, style, and position changes are restored. Scripted overrides can affect CAD document state, so avoid saving a posed assembly.

For the reviewed CX4250n pose, the lid lifts 40 mm, the faceplate moves 100 mm forward, the bay fillers move 40 mm forward, and the tray moves 20 mm rearward. The subfront stays installed. Treat these as model-specific reference dimensions and judge separation from the chosen camera on each chassis.

For the CX4200a overview, leave the rack ears, pull handles, and switch assembly in their installed positions. Hide the optional CX400-120B rear fan bracket and its 217-499 screws.

## Parts key and callouts

- Use one numbered callout labelled **Rack ear & pull handle**, with a link to `ref('rack-ears', 'Install rack ears & handles')`. Give the **Chassis wrap** its own callout.
- Label **Subfront**, **Filter foam**, and **Faceplate** separately when the foam is a separate layer. Put the foam leader tip on the black perforated strip just above the faceplate's top edge. Check the tip against the actual render.
- Use **Faceplate and dust filter** as one label for the cage-mounted filter on CX4712, CX4713, CX3701, CX3702, CX4250g/n, CX3250g/n, CX3251g/n, CX3252g/n, CX2257g, CX3150g/n, and CX3180g/n. Check the actual assembly when applying the convention to another model.
- Place every number badge entirely in white space, clear of the chassis silhouette and of the other badges. Route leaders so they do not cross. Use `right_padding_fraction` and `view_box` in the callout JSON if the diagram needs more room. When review names specific badges to move, preserve the others.
- After a replacement export, update the source hash, aspect ratio, and callout positions against the new image. Verify the full page for correct leader endpoints, readable part separation, and a matching numbered key. Keep review artifacts in the model's draft directory.
- When a coordinate grid is requested, use a 0.02 grid over the uncropped image, label the axes, and mark each current target with its number, label, and coordinates.

The rack ear and handle label and badge placement rules come from the November 6 and November 11 manual reviews. The ERA workflow and CX4250n pose come from the November 18–20 Solid Edge sessions.

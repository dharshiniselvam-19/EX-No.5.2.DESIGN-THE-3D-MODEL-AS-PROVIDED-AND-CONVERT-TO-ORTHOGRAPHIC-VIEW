# EX No.5.2.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:26/11/2026

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
Open Autodesk Fusion 360 and create a new design
Launch Autodesk Fusion 360 on your computer.
Wait for the software to load completely.
Click File → New Design to open a new design workspace.
<img width="1028" height="685" alt="Screenshot 2026-11-26 065801" src="https://github.com/user-attachments/assets/536f19f9-f66f-4688-b7ee-2e8fd6018d80" />

Ensure that the design workspace is set to Design.
Change the units to millimeters if required by selecting Document Settings → Units → Change Active Units.
Select Millimeters (mm) and click OK.
Save the project by clicking File → Save and enter an appropriate design name.

2. Create a sketch for the tabletop
Click the Create Sketch option from the toolbar.
Select the XY plane from the origin planes.
<img width="603" height="566" alt="Screenshot 2026-10-14 154250" src="https://github.com/user-attachments/assets/53efb811-dcb1-4ff2-a148-374dd53fa87f" />

The sketch workspace will open with a 2D grid.
Select Rectangle → 2-Point Rectangle from the Sketch toolbar.
Click on the sketch area and draw a rectangular profile for the tabletop.
Convert the sketch into hybrid.
<img width="660" height="440" alt="Screenshot 2026-11-26 064939" src="https://github.com/user-attachments/assets/96f1c8ad-4377-48ed-9583-7270b5bf1ccf" />


Press the D key to activate the Dimension command.
Select the horizontal edge and enter the tabletop length as 600 mm.
Select the vertical edge and enter the tabletop width as 600 mm.
Ensure that the rectangle forms a closed profile.
Click Finish Sketch to complete the tabletop sketch.

3. Extrude the tabletop
Select the completed rectangular sketch.
Click the Extrude command from the Create menu or press the shortcut E.
<img width="757" height="557" alt="Screenshot 2026-11-26 065029" src="https://github.com/user-attachments/assets/08be30ff-ef9c-4cb8-aa85-57a46a83fb4d" />

Select the rectangular profile to be extruded.
Enter the extrusion distance as 30 mm.
Set the extrusion direction to one side of the sketch plane.
Ensure that the operation is set to New Body.
Preview the extrusion to confirm that the tabletop has a uniform thickness.
Click OK to complete the extrusion.
The tabletop will now appear as a solid rectangular slab in the 3D workspace.
<img width="523" height="443" alt="Screenshot 2026-11-11 190047" src="https://github.com/user-attachments/assets/bc95fd15-2aad-4804-93eb-3b58a64f3cab" />

4. Create the sketch for the first table leg
Rotate the model to view the underside of the tabletop using the Orbit tool.
Select the bottom face of the tabletop.
Click Create Sketch to begin a new sketch on the selected face.
Select the Rectangle → 2-Point Rectangle command.
Draw a small square near one corner of the tabletop.
Ensure that the square is positioned slightly inward from the tabletop edges.
Press D to apply dimensions to the square.
Select the horizontal side and enter 40 mm.
Select the vertical side and enter 40 mm.
Adjust the square position so that the leg is placed properly beneath the tabletop.
Click Finish Sketch to complete the leg profile.

6. Extrude the first table leg
Select the square sketch profile created for the leg.
Click Create → Extrude or press E.
<img width="683" height="728" alt="Screenshot 2026-10-14 150919" src="https://github.com/user-attachments/assets/a68a4dd1-5b4c-452b-a043-f3e0f060169a" />


Select the square profile if it is not already selected.
Change the extrusion direction so that it extends downward from the tabletop.
Enter the extrusion distance as 700 mm.
Select New Body under the Operation option.
Check the preview to ensure that the leg extends vertically downward.
Confirm that the leg is perpendicular to the tabletop.
Click OK to complete the extrusion.
The first table leg will now be created as a solid rectangular body.

7. Check the position and alignment of the table legs
Rotate the model using the Orbit tool to view the table from different angles.
Check the top view to verify that the legs are positioned symmetrically.
Check the side view to ensure that the legs are vertical.
Check the bottom view to confirm that the legs are properly positioned beneath the tabletop.
Make sure the legs do not extend outside the tabletop boundary.
Verify that all four legs have the same dimensions and length.
If any leg is incorrectly positioned, edit the pattern feature or sketch dimensions to correct it.

9. Combine the tabletop and legs
Go to the Solid workspace.
Select Modify → Combine from the toolbar.
In the Combine dialog box, select the tabletop as the Target Body.
Select all four table legs as the Tool Bodies.
Set the Operation type to Join.
Ensure that the legs intersect or contact the tabletop properly.
Disable Keep Tools if you want the original tool bodies to be consumed during the joining operation.
Check the preview to confirm that the tabletop and legs are combined correctly.
Click OK to complete the Combine operation.

10. Apply finishing operations
Go to the Modify menu.
Select the Fillet command.
Select the sharp edges of the tabletop or legs where rounding is required.
Enter a small fillet radius, for example 2 mm.
Preview the result to ensure that the edges are rounded smoothly.
Click OK to apply the fillet.
Avoid applying large fillet values that may alter the overall shape of the table.

11. Apply appearance and material
Click the Modify → Appearance option or press A.
Open the Appearance panel.
<img width="741" height="652" alt="Screenshot 2026-11-26 070617" src="https://github.com/user-attachments/assets/17307575-97cc-4070-a51b-2300e333d4dc" />

Select a suitable material appearance, such as wood, metal, or a plain solid colour.
Drag the selected appearance onto the tabletop.
Apply a suitable appearance to the legs if a different material is required.
Adjust the appearance to make the model look realistic.
Close the Appearance panel after completing the material application.
<img width="741" height="652" alt="Screenshot 2026-11-26 070617" src="https://github.com/user-attachments/assets/3af3130b-e688-4735-8f61-1ee859adfc67" />

12. Save the final design
Click File → Save.
Enter the final file name.
Click Save to store the design in Fusion 360.
Ensure that the design is saved successfully.
The completed table model can now be used for further modifications, rendering, or manufacturing-related operations.

the sketch:

<img width="925" height="667" alt="Screenshot 2026-11-26 064856" src="https://github.com/user-attachments/assets/ca3d8037-636a-48b9-a036-23b6491a4117" />

Output:

<img width="922" height="837" alt="Screenshot 2026-11-26 064626" src="https://github.com/user-attachments/assets/752c02a2-02e9-4fa9-98dd-71d422afe383" />


## RESULT:
Thus, the given 3D model is converted into orthographic view.

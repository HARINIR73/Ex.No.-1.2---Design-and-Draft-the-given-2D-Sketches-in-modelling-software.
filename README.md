# Ex.No.-1.2-Design and Draft the given 2D Sketches in modelling software.

## AIM
 To sketch the given drawing with dimensions using fusion 360 tool.
 
## REQUIREMENTS
 1. Autodesk fusion 360
 2. Windows 10
 3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
 4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
 
 ## PROCEDURE
 STEP-1: Start a new sketch
1. Open a new part or design.
2. Select Sketch > Create Sketch.
3. Choose the Front (XZ) Plane, or whichever plane gives you a straight-on view of the profile.
4. Make sure the sketch origin is visible. The origin will be the center of the part.
5.<img width="292" height="227" alt="Screenshot 2026-11-17 203411" src="https://github.com/user-attachments/assets/b313a558-3186-41d5-9ff1-5a2f1c56f198" />
     
STEP-2: Add construction centerlines
1. Choose Line and draw a vertical line through the origin.
2. Change that line to Construction or Centerline.
3. Draw a horizontal construction line through the origin as well.
4. Use the vertical line as the symmetry line. The left and right sides of the part should match.

STEP-3: Draw the top ring
1. Select Sketch > Circle > Center Circle.
2. Place the circle’s center on the vertical centerline, 65 mm above the origin.
3. Set its diameter to 32 mm.
4. Draw a second circle at the same center and set its diameter to 20 mm.
5. The larger circle is the outside of the top end; the smaller one is the hole.
6. Keep both circles centered on the vertical axis.
7.<img width="803" height="210" alt="Screenshot 2026-11-17 213008" src="https://github.com/user-attachments/assets/530cc654-7d10-41d6-90c1-d54a9c9cef09" />

STEP-4: Draw the side mounting ends
1. Draw a circle with a 20 mm diameter for the outside of the left mounting end.
2. Place its center 47 mm left of the vertical axis and 26 mm below the origin.
3. Draw a concentric circle with a 10 mm diameter to make the hole.
4. Repeat on the right side:
   - Outside diameter: 20 mm
   - Hole diameter: 10 mm
   - Center: 47 mm right of the vertical axis and 26 mm below the origin
5. Check that both side mounting ends are at the same height and equally spaced from the vertical axis.

   
STEP-5: Draw the bottom mounting end
1. Draw an outer circle with a 20 mm diameter on the vertical axis.
2. Place its center 50 mm below the origin. This comes from the drawing’s vertical dimensions: 26 mm down to the side-hole centerline, then 24 mm farther down.
3. Draw a concentric 10 mm diameter circle for the bottom hole.
4. Check that the bottom hole is centered on the vertical construction line.
5.<img width="542" height="137" alt="Screenshot 2026-11-17 213311" src="https://github.com/user-attachments/assets/5fb2014b-1ec7-42ad-a071-b815b08de1d9" />


STEP-6: Draw the center opening guide
1. Draw a 40 mm diameter construction circle centered at the origin.
2. Use it as a guide for the six-lobed center opening.
3. The Ø40 dimension indicates the size of the guide circle; the visible opening has curved lobes rather than a simple circular boundary.
4. Draw the opening’s six repeated sections around the center, following the shape in the drawing.
5. Add the R6 mm rounds at the small curved corners.
6. Trim away the construction circle and extra lines that are not part of the opening.
7. Confirm that the center opening forms one closed loop.

   
STEP-7: Draw the right side of the outer profile
1. Use arcs to connect the top ring to the right mounting end.
2. Follow the large R64 mm curve called out on the upper side of the drawing.
3. Continue the outline around the right mounting end, keeping the Ø20 mm outer circle as the rounded end.
4. Connect the right mounting end toward the bottom mounting end using the R20 mm and R10 mm curves where shown.
5. Add the small R7 mm curve near the outside of the side mounting end.
6. Apply tangent constraints wherever two arcs meet, so the transitions appear smooth.
7. Trim away circle segments that lie inside the main body. Keep only the segments that form the outside boundary.
8.<img width="696" height="546" alt="Screenshot 2026-11-17 213450" src="https://github.com/user-attachments/assets/c2de7a6a-1483-46c2-b18a-1a3dbf33e77c" />

STEP-8: Mirror the profile to the left
1. Select the right-side connecting arcs and outline segments.
2. Choose Sketch > Mirror.
3. Select the vertical construction line as the mirror line.
4. Confirm the mirrored arcs meet the top and bottom ends.
5. Trim any overlapping segments.
6. The finished outer boundary should be a single closed outline and symmetric about the vertical axis.


STEP-9: Review the complete sketch
Before finishing the sketch, check that it contains:
- One closed outer boundary.
- A top hole of Ø20 mm.
- Two side holes of Ø10 mm each.
- One bottom hole of Ø10 mm.
- One six-lobed center opening.
- Matching left and right outer curves.
Select Finish Sketch after the profile is closed.


STEP-10: Extrude the profile
1. Select Extrude.
2. Select the region inside the outer boundary.
3. Check that the top, side, and bottom holes, along with the center opening, remain empty.
4. Enter the thickness required by your assignment.
5. Press Enter to complete the extrusion.
6. <img width="826" height="520" alt="Screenshot 2026-11-17 213604" src="https://github.com/user-attachments/assets/b23f50cd-3faa-47e8-81e4-80bc080b0d2b" />

STEP-11: Inspect the finished 3D part
1. Rotate the part to compare it with the angled view in the image.
2. Check that the part has a consistent thickness.
3. Confirm that all four mounting holes and the center opening go through the part.
4. Look at the part from the front to check the outline against the 2D drawing.
5. If the arcs do not meet smoothly, edit the sketch and adjust their tangent constraints.
   

 ## SKETCH
 <img width="583" height="656" alt="Screenshot 2026-11-17 213801" src="https://github.com/user-attachments/assets/d6646f13-8f97-42af-9c9c-019db1a3a82c" />
 




 ## OUTPUT
 <img width="1920" height="1020" alt="Screenshot 2026-11-16 023700" src="https://github.com/user-attachments/assets/57cce3d9-5752-4a1d-8274-5d54174a408c" />

 
 ## RESULT
 Thus the given sketch is drawn and drafted using fusion 360 tool.

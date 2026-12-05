# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload
   
COMMANDS USED:

Align:
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view. The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation. Just select a few elements and the Align tool will sort them for you.

Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design. The inserted elements update with changes to the original design

Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

PROCEDURE:

Step 1: 
1.	Open Fusion 360 and start a new design.
 <img width="261" height="523" alt="image" src="https://github.com/user-attachments/assets/aafda6da-75d5-4779-8efe-4ba44dcd6b88" />

2.	Go to the design settings and change the design type from Parametric (Part Design) to Hybrid.
 <img width="320" height="222" alt="image" src="https://github.com/user-attachments/assets/c7f41865-d65b-460d-9e3f-77346ae6f368" />
 
<img width="338" height="128" alt="image" src="https://github.com/user-attachments/assets/56590a82-1fb8-4bee-b3aa-796b8efa7061" />

Step 2: Base plate (main gripper plate)
1.	Choose the Top plane and start a new sketch.
 <img width="224" height="359" alt="image" src="https://github.com/user-attachments/assets/65c446b6-c588-46f5-ba5b-2c416299a328" />

2.	Using the front view of the drawing, sketch the outline of the plate with the Line tool.
3.	Enter the given sizes: 30.3 mm, 14.1 mm and 17.6 mm.
4.	Draw the small mounting holes as 3 mm diameter circles and place them at the dimensions in the drawing.
5.	Draw one 17 mm diameter circle in the centre.
6.	Add the remaining dimensions and constraints (horizontal, vertical, concentric and so on) until the sketch is fully defined, then click Finish Sketch.
 <img width="206" height="179" alt="image" src="https://github.com/user-attachments/assets/9814fa2b-4d01-4665-ab39-aabe3482b868" />

7.	Extrude the sketch 3 mm, as in the other parts, so all the parts have the same thickness.
<img width="253" height="359" alt="image" src="https://github.com/user-attachments/assets/de8fd3fc-df85-4890-8c78-16fbb41a8929" />
 
Step 3: Gear
1.	Start a new sketch on the Top plane and draw a circle at the centre point.
2.	Go to Utilities → Add-Ins → Scripts and Add-Ins and run the Spur Gear script.
3.	Enter these values: 
o	Module: 1.125
o	Thickness: 3 mm
o	Root fillet radius: 0.1 mm
o	Centre hole diameter: 3 mm
4.	Generate the gear and move it to the correct position over the plate.
5.	Finish the sketch and extrude the gear 3 mm.
 <img width="224" height="462" alt="image" src="https://github.com/user-attachments/assets/01e95190-4dc4-4a54-be64-0bb3eec0bf53" />

 <img width="538" height="182" alt="image" src="https://github.com/user-attachments/assets/a8e41d7a-6584-4549-ae00-f17d23bc1e99" />

Step 4: Gear arm
1.	Start a sketch on the Top plane.
2.	Draw an arm that starts at the gear profile and runs to the opposite round end.
3.	Draw a circle at the free end of the arm. The distance between the two hole centres must be 31 mm.
4.	Make a 3 mm diameter hole at this free end.
5.	Extrude 3 mm and set the operation to New Component.
 <img width="336" height="457" alt="image" src="https://github.com/user-attachments/assets/173c26e9-997a-4048-ae0b-54e61ee03db2" />

Step 5: Connecting link
1.	Start a sketch on the Top plane.
 <img width="215" height="343" alt="image" src="https://github.com/user-attachments/assets/a747bfa6-8ecd-42a4-a8b6-7e19f1f62c6e" />

2.	Draw a straight link with the Line tool.
3.	Draw a circle at each end. The distance between the hole centres is 31 mm.
4.	Make one circle 7 mm and the other 3 mm in diameter.
5.	Join the two circles with lines to form the link body.
6.	Extrude 3 mm and set the operation to New Component.
   
Step 6: Clamp (gripping finger)
1.	Start a sketch on the Top plane.
2.	Draw a 10 mm circle for the rounded base and a 3 mm circle at the other end. The centre-to-centre distance is 22 mm.
3.	Draw the slanted gripping portion with the Line tool at an angle of 157.65°.
4.	Close the outline with lines and arcs. The overall length is 34.39 mm.
5.	Extrude 3 mm and set the operation to New Component.
   
Step 7: Assembly
1.	In the Browser panel, check each body.
2.	Right-click and use Create Components from Bodies to turn each body into its own component.
3.	Make the main plate the base and ground it.
4.	Line up the gear's centre hole with the mounting hole on the plate.
5.	Connect the link using its matching holes.
 <img width="269" height="484" alt="image" src="https://github.com/user-attachments/assets/3e8872d9-446e-4c94-b0e2-9ea8773896a1" />

6.	Use the Joint command to connect the parts. Use a Revolute joint where parts rotate (gear, link, clamp) and a Rigid joint where parts stay fixed.
   
Step 8: Motion check
1.	Select the revolute joint on the gear and use Drive Joints to rotate it.
2.	Make sure the gripper opens and closes smoothly with no parts colliding.
   
Step 9: Appearance
1.	Select each component and open Modify → Appearance.
2.	Apply aluminium or steel and give the base plate, gear, links and clamps different colours.
 <img width="471" height="492" alt="image" src="https://github.com/user-attachments/assets/b426fb0d-6785-4f3b-bbc0-7db3cae1d726" />

Step 10: Drawing
1.	Move to new and click drawing and make drawing sketches

 	<img width="285" height="180" alt="image" src="https://github.com/user-attachments/assets/adbbd1df-aeda-48fc-adfb-d3f0d090105a" />

 <img width="282" height="181" alt="image" src="https://github.com/user-attachments/assets/579edb98-4273-434b-a53c-0a0a62d605dc" />

INPUT:

<img width="823" height="727" alt="image" src="https://github.com/user-attachments/assets/4d3a74e0-fce9-4c06-9798-18fbafa6c5ac" />


## OUTPUT:
<img width="940" height="677" alt="image" src="https://github.com/user-attachments/assets/adbdc051-2abb-4459-8d78-e98f7a5a3ce5" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done

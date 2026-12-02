# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE:23-11-2026

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:

### 1. Change the design to Hybrid Design

1. Open the design in Fusion.
2. In the Browser, right-click the top-level design name.
3. Choose **Convert Design Type**.
4. Select **Hybrid Design** and confirm.
6. Set the document units to **mm** and save the design.
<img width="1920" height="1004" alt="Screenshot (427)" src="https://github.com/user-attachments/assets/1149f03e-0e12-4375-b87b-b7ab811ebee6" />

### 2. Sketch the chair side frame

1. Create a new component named **Side Frame**.
2. Start a sketch on a vertical plane, such as the **YZ plane**.
3. Use **Line** to draw the closed side profile : the sloping back support, rear leg, front leg, and seat-level connecting section.
4. Apply the visible dimensions:
   - Sloping back portion: **56 mm**
   - Rear-leg vertical dimension: **46 mm**
   - Front-leg vertical dimension: **40 mm**
   - Horizontal distance across the profile: **43 mm**
   - Frame member thickness: **6 mm**
5. Add horizontal, vertical, and coincident constraints so the profile is closed and aligned.
6. Check the shape and dimensions, then finish the sketch.
<img width="1920" height="1011" alt="Screenshot (550)" src="https://github.com/user-attachments/assets/b8267640-0d0b-47a4-a667-d660b8c10380" />

### 3. Extrude and fillet the side frame

1. Select the side-frame profiles shown in the extrusion screenshot.
2. Choose **Extrude** and enter **8 mm**. 
3. Set the operation to **New component** .
4. Select the top edge of the sloping backrest.
5. Choose **Modify → Fillet** and enter **3 mm**.
6. Confirm the fillet and inspect the rounded top.
7. Hide the Side Frame component using its visibility icon in the Browser.
<img width="1920" height="1011" alt="Screenshot (552)" src="https://github.com/user-attachments/assets/4b472fc7-d12b-42c6-ae94-aea17b17ebb0" />

### 4. Create the rectangular seat or support

1. Create a new component named **Seat Support**.
2. Start a sketch on the plane shown in the step images.
3. Use **Line** or the rectangle tool to draw a closed rectangle.
4. Dimension it **35 mm × 7 mm**.
5. Finish the sketch.
6. <img width="1920" height="1000" alt="Screenshot (553)" src="https://github.com/user-attachments/assets/48064581-7ebd-4e10-8b6c-38e203a3a84e" />

7. Select the rectangular profile and choose **Extrude**.
8. Enter **45 mm** and set the operation to **New component**
9. Keep the body in the **Seat Support** component, then hide the component while preparing the assembly.
<img width="1920" height="1031" alt="Screenshot (554)" src="https://github.com/user-attachments/assets/e026e96c-0437-40a6-980c-6ec98a30821d" />

### 5. Copy the side frame

1. Show the **Side Frame** component.
2. Select it in the Browser and choose **Copy**, then **Paste** or **Duplicate** to create a second instance.
3. Keep the copy as a separate occurrence so it can be positioned independently.
4. Rename it **Side Frame:2**.
5. Hide the side-frame instances as needed while you set up the assembly.
<img width="1920" height="1007" alt="Screenshot (556)" src="https://github.com/user-attachments/assets/91c9742d-9e2e-43fe-af4a-433fb783a01d" />

### 6. Assemble the chair frame and seat

1. Show the components needed for the assembly.
2. Ground one Side Frame so it stays in place.
3. Choose **Assemble → Joint** and position the Seat Support between the side frames.
5. Position the second Side Frame parallel to the first, with the seat/support between them.
<img width="1920" height="1007" alt="Screenshot (555)" src="https://github.com/user-attachments/assets/7ae3ba08-37bd-4be3-ab2e-a58a36632189" />

### 7. Add the two back rails

1. Select the inside face of one sloping back support and choose **Create Sketch**.
2. Draw the sketch normal to that face.
3. Use **Line** or the rectangle tool to draw two small, closed rectangles across the back support.
4. Apply the screenshot’s **4 mm** and **6 mm** dimensions. Check the original sketch to confirm which dimension belongs to each rectangle.
6. Finish the sketch.
<img width="1920" height="1011" alt="Screenshot (557)" src="https://github.com/user-attachments/assets/9f5db085-5d5e-4c6d-9346-1bc02e257413" />

8. Select both profiles and choose **Extrude**.
9. Extrude the rails across the gap until they meet the opposite side frame.
12. Inspect the chair from the front, side, and isometric views. Confirm the rails span the gap and the parts fit together.

### 8. Check and save the assembly

1. Show all components.
2. Check that the side frames are parallel, the seat/support is level, and both back rails connect to the supports.
3. Look for gaps or overlapping parts at the joints.
4. Save the design.
<img width="1920" height="1011" alt="Screenshot (558)" src="https://github.com/user-attachments/assets/2ee71066-ca7e-45cf-8c04-8b5ea055fd44" />

### 9. Create the drawing

1. Save the design.
2. Choose **Drawing → From Design**.
3. Select the full assembly as the drawing contents.
4. Choose the required sheet size, units, and projection standard.
5. Place a front or side view, then add projected views and an isometric view.
6. Add dimensions for the side-frame profile, **8 mm** extrusion, **3 mm** fillet, **35 × 7 mm** seat/support sketch, **45 mm** extrusion, and back rails.
8. Check that the views and dimensions are readable, then save or export the drawing in the required format.

## INPUT: 
![image](https://user-images.githubusercontent.com/113594316/199641859-1ebade5e-7bb4-4047-aa4b-89ae1d934ba0.png)

## OUTPUT:
<img width="1920" height="1007" alt="Screenshot (560)" src="https://github.com/user-attachments/assets/d173c35b-a392-4d69-9228-2d2ceced595c" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done

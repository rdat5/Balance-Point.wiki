# Balance Point Menu

## Balance Point

<img width="359" height="413" alt="MainMenu2" src="https://github.com/user-attachments/assets/f7e96918-7af2-4d76-8fe8-4df09a265774" />

- **Mass Object Group List**
    - **Mass Object Group** - A collection of properties used for Balance Point features. You'll typically have one Mass Object Group per character.
        - The **checkbox** lets you enable or disable the drawing of a specific Mass Object Group
        - You can change its name, view its total mass, and change the color of the center of mass marker and floor marker.
    - The **+** and **-** buttons add or remove Mass Object Groups.
    - the **Visibility** icon toggles visibility of all Balance Point viewport drawings.
- **Mass Collection** - Collection containing your character's mass objects. You'll usually want one character's mass objects to be in one collection. You can have more than one Mass Collection and they will all contribute to the total mass. For example, one collection could contain the character's mass objects, while another collection could contain mass objects for something they might pick up. You can even add another character's Mass Collection for more complex interactions, such as one character carrying another.
    - The **+ Add New** and the **-** buttons will add or remove new Mass Collections. 
    - The float property to the right controls the **influence** the collection has on the Mass Object Group's total mass. It ranges from **0.0 (no influence)** to **1.0 (full influence)**.
- **CoM Location** - World Location of the Center of Mass. Updates on depsgraph change. Read only.
- **Armature** - The character's rig. Required for some of the physics features.
- **Root Bone** - The root bone of the rig. Required for some of the physics features.
- **Enable COM Object Tracking** - When enabled, a designated object will follow the center of mass.
- **COM Object** - The object you want to track the center of mass.
- **Floor Level** - The height at which the Center of Mass floor marker will be placed.

***

<img width="395" height="225" alt="DrawSettings" src="https://github.com/user-attachments/assets/e95f3f76-793d-4641-95dc-54e352c532aa" />

- **Draw Settings** - Controls how various visualizations will be drawn, changing the size of the various points.
    - **Center of Mass Point Size** -Size of the the Center of Mass point, in pixels.
    - **CoM Floor Marker Size** - Size of the floor marker showing where the Center of Mass hits the ground. This is a multiple of the default size (10 cm). Can be disabled by setting to 0.0.
    - **Reference Point Size** - Size of the Start Point and Reference Point for the Ballistics Ruler, in pixels.
    - **Ballistics Point Size** - Size of the points on the Ballistics ruler indicating a frame, in pixels.
    - **Motion Path Point Size** - Size of the points on the baked motion path indicating a frame, in pixels.
    - **Rotation Axis Line Size** - Length of the rotation axis line. This is a multiple of the default size (2m). Can be disabled by setting to 0.0.
    - **Drawing Opacity** - Overall opacity of all Balance Point viewport drawing.
    - **Draw Volume** - Show volume of mass shapes as a sphere.
    - **Volume Color** - Change color and opacity of volume shapes

***

<img width="374" height="105" alt="CoMMotionPath" src="https://github.com/user-attachments/assets/27360dd3-d34e-4b75-83c7-760a208929ef" />

- **Center of Mass Motion Path** - Draws the motion path of the character's center of mass over a specified frame range.
    - **Calculate Center of Mass Motion Path** - Iterates through the frame range and records the world-space location of the Center of Mass, caches it, and draws it as a path.
    - **Clear** - Clears the cached Center of Mass motion path.

***

<img width="415" height="439" alt="RootMotion" src="https://github.com/user-attachments/assets/35a588b8-e6dd-4f11-8774-e0958577a817" />

- **Root Motion Baking** - Bakes the root bone to track the Center of Mass over the specified frame range. Intended primarily for creating root motion animation for game development.
    - **Root Motion Range Start / End**
    - **Track COM** - Select which axes the root bone will follow the Center of Mass on. For example, here you can have the root bone track the CoM on X, and Y, but not Z.
    - **Limit Location** - Sets the root bone's position on axes that are *not* selected in Track COM. For example, you can track X and Y while forcing Z to remain at 0.
    - **Bake Root Relative to COM** - Bakes the root bone while maintaining a fixed offset from the Center of Mass. This can be useful for vertical root motion.
    - **Relative Distance** - The offset from the Center of Mass that the root bone should maintain during the bake. For example, to keep the root bone 1 m below the Center of Mass, set this to `(0.0, 0.0, 1.0)`.
    - **Set Current COM Height to Z Distance** - Helper operator that sets the Z value of the Relative Distance to the vertical distance between the Center of Mass and the root bone at the current frame.
    - **Control Bones** - Pose bones that move the character but are *not* the root bone. Depending on your rig, these might be the immediate children of the root bone. If selecting these bones moves the entire character, they should be set as control bones. During baking, these bones are keyframed every frame so their animation stays intact while the root bone is moved.
        - **Add Selected Control Bones** - Adds the selected pose bones as control bones, if they're not already set and listed.
        - **X** - Removes the bone from the control bones list.
    - **Clear Root Bone Rotation** - Resets the root bone's rotation during the bake range. Enabled by default, since rotating the root bone during root motion is usually undesirable.
    - **Bake Root Motion** - Bakes the root bone and control bones over the specified frame range using the selected settings.

***

## Physics Tools

<img width="383" height="201" alt="ReferencePoints" src="https://github.com/user-attachments/assets/8ab5e52b-0f7e-4bc3-8b57-b4d7fedccdfb" />

- **Reference Points** - Points used to define the Ballistics Ruler and to assist with aligning the initial rotation axis for the ballistics arc.
    - **Visibility Icon** - Click to toggle drawing the reference points on the viewport
    - **Start Point** - The starting point of the Ballistics Ruler, evaluated at the first frame of the Baking frame range.
        - **Color** - Customize the Start Point's color.
        - **Location** - World-space location of the Start Point.
        - **Set Starting Point to 3D Cursor** - Sets the Start Point to the 3D cursor's location.
        - **Set Starting Point to Center of Mass** - Sets the Start Point to the character's Center of Mass.
    - **Reference Point** - The point the Ballistics Ruler reaches at the specified Time of Flight.
        - **Color** - Customize the Reference Point's color.
        - **Location** - World-space location of the Reference Point.
        - **Set Reference Point to 3D Cursor** - Sets the Reference Point to the 3D cursor's location.
        - **Set Reference Point to Center of Mass** - Sets the Reference Point to the character's Center of Mass.

***

<img width="360" height="163" alt="RotationAxis" src="https://github.com/user-attachments/assets/ff64745f-f3a9-4c68-8ffa-7b1544345626" />

- **Rotation Axis** - Settings related to the character's angular momentum during the ballistics arc.
    - **Visibility** - Toggles drawing of the rotation axis (same color as the Center of Mass point).
    - **XYZ Axis** - Initial Axis of Rotation for the rotation that occurs during the ballistics arc.
    - **Inertia Tensor** - A 3x3 matrix describing the character's moments of inertia about different axes. Used to generate the character's rotation during the ballistics arc.
    - **Align Axis to 3D Cursor** - Aligns the axis perpendicular to the 3D cursor, relative to the Z-axis. Useful for making the character flip toward or away from the cursor.
    - **Align Axis to Reference Point** - Aligns the axis perpendicular to the Reference Point, relative to the Z-axis.
    - **Align Axis to 3D Cursor and Reference Point** - Aligns the axis based on the perpendicular angle of the triangle formed by the Center of Mass, the 3D cursor, and the Reference Point.

***

<img width="364" height="259" alt="BallisticsRuler" src="https://github.com/user-attachments/assets/e15d56bd-b59f-429a-a70b-1f072bac1377" />

- **Ballistics Ruler** - Uses the Start Point, Reference Point, Time of Flight, and Gravity to draw a projectile path. The Ballistics Ruler can be used in a Mass Object Group without a Mass Collection or Armature. This is useful if you just need a ballistic reference for manual animation.
    - **Visibility** - Toggles drawing of the Ballistics Ruler.
    - **Frame Range Start / End** - Duration of the ballistics arc.
    - **Frame Rate** - Should match your scene's render frame rate for accurate physics calculations.
    - **Gravity** - Gravity used in the ballistic calculation. Defaults to Earth's approximate gravity (9.81 m/s²).
    - **Time of Flight** - Time, in seconds, for the character's CoM to travel from the Start Point to the Reference Point.
    - **Damping Vector** - Damping Factor Vector used for linear drag, which can be customized per axis. If set to (0, 0, 0), ballistics calculations will assume no air resistance. While not a full fluid-dynamic drag simulation, it's a way to simulate air resistance and terminal velocity.
    - **Terminal Velocity** - Maximum constant falling speed the character will reach

***

<img width="446" height="212" alt="Baking" src="https://github.com/user-attachments/assets/2d3c11fb-75a0-499a-8ef2-eee0982fbe26" />

- **Baking**
    - **Frame Range Start / End** - Same as the Ballistics Ruler frame range.
    - **Frame Rate** - Should match your render frame rate for accurate physics calculations.
    - **Enable Rotation** - If disabled, only the root bone's translation will be baked.
    - **Initial Angular Velocity** - The amount the character initially rotates around the Axis set in the Rotation Axis section at the Center of Mass. Measured in degrees per second.
    - **Bake Physics** - Bakes root bone location and rotation to produce an approximately physically accurate ballistics arc for the character. The result follows the Ballistics Ruler and is defined by the Start Point, Reference Point, Gravity, Time of Flight, Rotation Axis, and Initial Angular Velocity.

***

## Mass Property Editing

<img width="370" height="568" alt="MassPropertyEditing" src="https://github.com/user-attachments/assets/a551857e-4940-4a03-aeb5-7faf309c7168" />

- **Mass Properties** - Adds or removes the `active`, `density`, and `volume` custom properties on selected mesh objects.
    - `active` - Determines whether the object contributes to Center of Mass calculations.
    - `density` - Used to calculate the object's mass.
    - `volume` - Used to calculate the object's mass. Can be calculated using **Calculate Volume of Selected**.
- **Density Value** - Value used to apply the density to selected objects with Set Density of Selected. Units are in grams per cubic centimeter.
- **Set Density of Selected** - Sets the density of selected objects to the Density Value.
- **Calculate Volume of Selected** - Calculates the volume of the selected objects and sets each one, in cubic centimeters.
- **Origin to Center of Mass (Volume)** - Mass objects must have their origins set to their individual centers of mass.  
  This runs Blender's **Set Origin -> Origin to Center of Mass (Volume)** operator on the selected objects.
- **Set Active** - Sets selected objects as active or inactive, or toggles between the two. Active objects are displayed as solid, while inactive objects are displayed as wireframe.
- **Selected Mass Objects** - Displays information about the currently selected mass objects. You can also manually edit volume and density values here.![bp_menu](https://user-images.githubusercontent.com/42378063/227682709-262b24f0-9f27-4d9a-b770-d9e481cb2827.jpg)

# Balance Point

* **CoM Tracking Enabled/Disabled** - Enables/disables active tracking for groups centers of mass

* **CoM Drawing Enabled/Disabled** - Enables/disables active drawing centers of mass markers

* **Mass Object Groups** - List of groups with their own center of mass collections and markers

    * **Visible (Eye Icon)** - Enables/disables visibility of this group's center of mass marker

    * **Mass Object Collection** - Collection containing all of the objects with mass properties that contribute to the center of mass

    * **CoM Marker Scale** - Customize the size of the center of mass marker

    * **Color** - Customize the marker color of this specific group

    * **Floor Level** - Customize the floor level of where the marker will be drawn to

    * **Draw Line to Floor** - Draws a line from the center of mass to the floor level

    * **Total Mass** - Combined mass of all objects in the mass object collection in kilograms

    * **Center of Mass** - Location of the center of mass in 3D space
* **Add/Remove Mass Object Group** - Adds a new group with its own center of mass. 'Remove' deletes the last group added.

# Mass Properties

* **Mass Properties** - Add/removes _active_, _density_, and _volume_ custom properties to the selected mesh objects

    * _active_ - Determines if the object is used in calculating the center of mass. Can be toggled on and off.

    * _density_ - Used to calculate mass of the object.

    * _volume_ - Used to calculate mass of the object. Can be calculated with 'Calculate volume of selected'.

* **Density** - Sets the input value as density of selected objects. Units are in grams per cubic centimeter

* **Calculate Volume of Selected** - Gets the volume of the selected object and sets it in its mass property in cubic centimeters.

* **Origin Setting** - Mass objects need to have their origins set to their individual center of masses. This performs the Blender operator 'Set Origin > Origin to Center of Mass (Volume)' on the selected objects.

* **Set Active** - Set the selected object as active/inactive, or toggle between the two. Active objects are set to display as solid, and inactive objects as wireframes.

* **Selected Mass Objects** - Shows info about the selected mass objects. You can also manually edit the volume and density of the object here.
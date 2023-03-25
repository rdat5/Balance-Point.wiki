![bp_menu](https://user-images.githubusercontent.com/42378063/227682709-262b24f0-9f27-4d9a-b770-d9e481cb2827.jpg)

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
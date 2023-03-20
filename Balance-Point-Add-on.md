# Balance Point Add-on
![menu](https://user-images.githubusercontent.com/42378063/226217445-5ea1ec31-6a54-477e-b100-e193c7a95752.jpg)

* Center of Mass Settings

    * **Mass Object Groups** - Contains all groups with their own center of mass markers

        * **Mass Object Collection** - Collection containing all of the objects with mass properties that contribute to the center of mass

        * **Draw Line to Floor** - Draws a line from the center of mass to the floor level

        * **Floor Level** - Customize the floor level

    * **Add/Remove Mass Object Group** - Adds a new group with its own center of mass. 'Remove' deletes the last group added.

    * **CoM Marker Scale** - Size of the center of mass marker

    * **CoM Marker Pixel Width** - Thickness of the CoM marker lines

    * **CoM Marker Color** - Customize the color of the center of mass marker

    * **Update On/Off** - Toggles showing the center of mass marker

* Mass Properties

    * **Mass Properties to Selected** - Adds _active_, _density_, and _volume_ custom properties to the selected mesh objects

        * _active_ - Determines if the object is used in calculating the center of mass. Can be toggled on and off.

        * _density_ - Used to calculate mass of the object.

        * _volume_ - Used to calculate mass of the object. Can be calculated with 'Calculate volume of selected'.

    * **Calculate Volume of Selected** - Gets the volume of the selected object and sets it in its mass property.

    * **Set Selected Origin(s) to Object CoM** - Mass objects need to have their origins set to their individual center of masses. This performs the Blender operator 'Set Origin > Origin to Center of Mass (Volume)' on the selected objects.

    * **Set Active to Selected** - Set the selected object as active/inactive, or toggle between the two. Active objects are set to display as solid, and inactive objects as wireframes.

    * **Selected Mass Objects** - Shows info about the selected mass objects. You can also manually edit the volume and density of the object here.

    * **Total Mass of Selected** - Shows the total mass of the selected mass objects.
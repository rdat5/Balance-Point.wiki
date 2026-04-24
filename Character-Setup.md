# Character Setup

- Once you have you have your character modeled and rigged, you can set your character up to use Balance Point

## Step 1 - Initial Setup

<img width="1447" height="761" alt="step1" src="https://github.com/user-attachments/assets/f9259fee-bb6e-4e16-9dd4-c66173eb721e" />

1. Add a new Mass Object Group by clicking the **+** button. 
2. You can change the name of the Mass Object Group by double clicking its name in the list.
3. Add a new Mass Collection property in the Mass Object Group, and create a collection to hold the character's Mass Objects and set it as the Mass Collection.
4. Set the character's rig as the **Armature**.
5. Set the root bone.
6. To take advantage of the physics features, make sure you have the root bone's rotation mode set to Quaternion.

## Step 2 - Creating the Mass Objects

<img width="1457" height="622" alt="step2" src="https://github.com/user-attachments/assets/7637809f-f6a9-4ec1-aee9-6c2814934f93" />

Create discrete mesh objects segmented at the joints of the deformation bones of the character's rig to represent its volume. Make sure each mesh is non-manifold, have no inverted normals, and no self-intersecting parts. Each Mass Object should be inside the collection you set as the Mass Collection.

In this example, I created a duplicate of the character mesh and used booleans to split it into segments. The resulting shapes will be used to calculate the volume of the character. Primitive shapes can be used as well, such as cylinders for arms, cubes for hands, etc.

## Step 3 - Mass Property Editing

<img width="1407" height="624" alt="step3" src="https://github.com/user-attachments/assets/a0dd78fd-8c03-45fd-96d3-5aa42131d3a2" />

1. Select all of the Mass Objects in the character's Mass Collection
2. Click **Add** in Mass Properties to give the Mass Objects *density* and *volume* properties. These are used to calculate the mass of each Mass Object.
3. Click **Calculate volume of selected** to calculate the volume and set its value for each selected Mass Object.
4. Click **Origin to Center of Mass (Volume)** to set the origin of each of the Mass Objects to its respective center of mass.
5. If you want to customize the density of particular **Mass Objects,** use **Set density of selected** and the **Density** setting to apply a custom density to the desired Mass Objects.

*Note: The density of human body segments varies by the ratio of bone, muscle, fat, etc. in that segment. There are studies finding average density values for each body segment, but it varies on the character (A character with a lot of body fat vs a lot of muscle). Consider that fat tissue is less dense (~0.9 $g/cm^3$) than muscle tissue (~1.06 $g/cm^3$). Since this is all approximate anyway, you'll probably be fine with the default 1.0 for a good approximate density, but it's worth keeping in mind.*

## Step 4 - Attach Mass Objects to the Armature

<img width="629" height="545" alt="step4" src="https://github.com/user-attachments/assets/2c73fa3d-15ca-49b9-bf2d-dc00edd0bea4" />

Set each **Mass Object** as the child of its corresponding deformation bone in the character's rig. 

One way to do this is to:
1. Select the **Mass Object**
2. **Shift + select** the armature
3. **Change to pose mode**
4. **Select the deformation pose bone**
5. **Set the bone as the parent**.

To make the process easier, you can also set **Set Parent To Bone** as a Quick Favorite

## Step 5 - Mass Objects Complete

<img width="815" height="627" alt="step5" src="https://github.com/user-attachments/assets/ddcc430d-87e6-46f8-b7f8-3a3fc271bb77" />

By now, each **Mass Object** should each:

- Have **density** and **volume** properties
- Have their origin set to their center of mass
- Be a child of their corresponding bone in the rig
- Move with its parent bone when the rig is posed

## Step 6 - Finish

<img width="1243" height="624" alt="step6" src="https://github.com/user-attachments/assets/95c2d635-6945-4479-8aad-587776acb90d" />

1. You can now enable center of mass drawing by clicking the visibility icon if it's not already enabled. 
2. The calculated center of mass will show up on the viewport, as well as where the center of mass is on the floor (CoM Floor Marker) according to the floor setting.
3. The Mass Collection can be hidden if desired.

Your character is now set up to use Balance Point.
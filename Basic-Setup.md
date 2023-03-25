_Note:_ Some elements may look slightly different to the current version

# Step 1 - Start
1. Starting with a simple rigged character

![step01](https://user-images.githubusercontent.com/42378063/226225136-2a06945e-6c8f-4652-903b-b2d8d986acac.jpg)

# Step 2 - Create Body Segments
2. Create mesh objects approximating each segment of the body. Here, a copy of the character was sliced with the knife tool at the joints of the armature, and the cut parts were filled in to create manifold meshes. Another option is to use the Boolean modifier to split the segments up. Simpler objects will work as well, such as cylinders and capsules

![step02a](https://user-images.githubusercontent.com/42378063/226225157-dd5d711d-823f-4b24-8c25-7b0ca701c8a7.jpg)
![step02b](https://user-images.githubusercontent.com/42378063/226225159-56bc388b-6ddb-48d0-bca5-7127c1fd614c.jpg)

# Step 3 - Adding Mass Properties

3. With all of the intended mass objects selected, 'Add' mass properties. They should each now have 'active', 'density' and 'volume' properties you can edit.

![step03a](https://user-images.githubusercontent.com/42378063/226225174-796d3417-6206-44e8-a6a6-b8aae2dd6707.jpg)
![step03b](https://user-images.githubusercontent.com/42378063/226225175-11785d9f-e07d-4237-a11e-1dfb4c234e0f.jpg)

# Step 4 - Calculate Volume

4. With the mass objects selected, 'Calculate volume of selected'.

![step04a](https://user-images.githubusercontent.com/42378063/226225186-5e0d5b42-c5b3-486d-897e-856fe37ac5f5.jpg)
![step04b](https://user-images.githubusercontent.com/42378063/226225187-af409ae5-ded2-4164-b9be-a2cb7ddff443.jpg)

# Step 5 - Set Origins of Mass Objects

5. With mass objects selected, use 'Origin to Center of Mass (Volume)' to set each individual origin.

![step05a](https://user-images.githubusercontent.com/42378063/226225215-9d3a29c8-5a4d-46a7-83d4-21e81ea41da3.jpg)
![step05b](https://user-images.githubusercontent.com/42378063/226225212-78ec2beb-056c-43fc-a499-aa7030fda9a8.jpg)

# Step 6 - Attach Mass Objects to Armature

6. Attach each mass object to their respective bone in the armature. One way to do this is to shift + select the object, then the armature, then change to pose mode, then select bone and set the bone as the parent.

![step06](https://user-images.githubusercontent.com/42378063/226225230-bf1b2795-51e2-4c50-ae16-54d6bb4d055b.jpg)

# Step 7 - Attached Mass Objects

7. Each mass object should move around with the armature with their individual origins intact.

![step07](https://user-images.githubusercontent.com/42378063/226225326-86a07164-67cd-4c8a-966d-199d6949e6a5.jpg)

# Step 8 - Set Mass Object Collection

8. Make sure the collection containing the mass objects is set. You can add more mass object groups with their own collection of mass objects as well.

![step08](https://user-images.githubusercontent.com/42378063/226225356-67b0a22c-55d4-41e6-81bb-b4b72dbff1fb.jpg)

# Step 9 - Track Center of Mass, Show Markers

9. Make sure 'CoM Tracking' is enabled to track the center of mass of collection you set in the previous step. Then enable 'CoM Drawing' to draw the center of mass markers on the viewport.

![step09a](https://user-images.githubusercontent.com/42378063/227685404-97e1e3c8-b772-49be-85c1-fed11a8a681b.jpg)

![step09b](https://user-images.githubusercontent.com/42378063/226225577-a51c715e-6b59-4da0-a103-2e5f6c745f17.jpg)

# Step 10 - Setup complete

10. Mass objects can now be hidden, and setup is complete

![step10a](https://user-images.githubusercontent.com/42378063/226225604-bf337373-303a-4a30-8b0e-b00984a8b793.jpg)
![step10b](https://user-images.githubusercontent.com/42378063/226225607-3f222d2a-e156-4f10-bfbf-d25f8b6eea61.jpg)
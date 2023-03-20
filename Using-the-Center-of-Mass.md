# Using the Center of Mass

## Support Polygon

* Consider where the character's feet meets the floor. Both feet form a shape that is the character's 'support polygon' which represents the characters 'point of contact' with the floor. If the center of mass falls within this shape, the character would be balanced at this point in time. If center of mass falls outside this 'support polygon', they would be imbalanced and if not corrected, will tip over and fall. *Note: This polygon was made to demonstrate this idea and is not a feature yet*

![tip1a](https://user-images.githubusercontent.com/42378063/226226678-8700bec4-19e5-41e0-90d9-b58f9a651d6e.jpg)
![tip1b](https://user-images.githubusercontent.com/42378063/226226679-37ff3193-b48b-44a9-8c5c-60bb6822bf26.jpg)

## Adding More Mass Objects and Using Density
* Add objects for the character to interact with by preparing them just as you did with setting up the character mass objects, (giving them mass properties, setting volume and origins). Add them to the 'Mass Object Collection'. Set them as 'active' or 'inactive' depending on if you want them to effect the entire center of mass. Remember that you can change the density of mass objects. Here the character is holding a hammer, with the hammerhead set as a higher density. This gives it more weight when calculating the center of mass.

![tip2](https://user-images.githubusercontent.com/42378063/226227259-e608747c-3576-49ca-aa56-76cac1fed42e.jpg)

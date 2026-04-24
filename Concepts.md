# Concepts

## Center of Mass

The [center of mass](https://en.wikipedia.org/wiki/Center_of_mass) of a character is the point where the entire mass of an object can be assumed to be concentrated for the sake of applying certain physics, such as determining balance, or ballistics arcs for motions such as leaping.

<img width="527" alt="_com1" src="https://github.com/user-attachments/assets/933c300c-5cf5-4e62-bf6e-2b7ccf57c3cf" />

For a rigid object, the center of mass is fixed relative to the object, but for articulated characters, the center of mass will move as the character does. We can approximate the center of mass of a character by segmenting them into rigid shapes and getting the mass-weighted average location of each segment.

## Grounded Characters: Balance and the Support Polygon

<img width="414" alt="supportpoly1" src="https://github.com/user-attachments/assets/8b54e0e6-6ccb-4d9e-86d5-d3eed7327d15" />

Consider the the **Support Polygon**, which is formed by the perimeter of the contact points of the character to the floor (usually the feet when standing). Here the support polygon has been drawn with the annotate tool to illustrate the concept.

For static poses, if the **CoM Floor Marker** (the CoM projected vertically onto the ground) stays within the **Support Polygon**, the character is balanced. If it falls outside the support polygon, the character would be unbalanced and topple toward the CoM and need to shift their weight to get back in balance.

<img width="386" height="650" alt="supportpoly3" src="https://github.com/user-attachments/assets/642a2ab2-79d6-4faf-8d7a-271c9ce1317b" />

For grounded movement such as walks or runs, locomotion requires controlled imbalance, resulting in the CoM often being outside of the support polygon, which changes shape to accommodate one or both feet at a time.

## Airborne Characters, the Center of Mass and the Ballistic Arc

<img width="411" alt="airborne2" src="https://github.com/user-attachments/assets/b75a49f3-f889-4701-927a-00904afbc530" />

When a character leaves the ground, by jumping, being launched, etc., their center of mass follows a predictable parabolic arc. Regardless of how they move while airborne, the path of the center of mass cannot be changed by their internal motion.

<img width="304" alt="airborne1" src="https://github.com/user-attachments/assets/5d1dd2f8-969c-4971-8c1e-6b7a80542847" />

The same principle applies in zero gravity: if a character is floating in space at rest, the center of mass will remain fixed in space despite any internal motion.

## Rotation, Inertia, and Axis Drift ###

While airborne, assuming no external torque is being applied, objects rotate around their center of mass, and angular momentum is conserved. How the character is posed changes how mass is distributed, which changes how fast the character spins, and the axis they spin on.

<img width="427" alt="angularmomentum1" src="https://github.com/user-attachments/assets/ec562241-7924-4159-941f-b0f6d9d787c2" />
<img width="216" height="212" alt="moi" src="https://github.com/user-attachments/assets/13b530ed-67f2-4ca9-8bde-883e85f142b2" />

As the character curls inward, mass moves closer to the CoM, reducing moment of inertia and increasing spin speed. When they extend outward again, inertia increases and the spin slows down.

<img width="355" height="329" alt="nutation" src="https://github.com/user-attachments/assets/a6e7b04c-d00d-49b8-bf80-8053711d46a5" />

When mass is distributed asymmetrically relative to the initial rotation axis, rotation occurs about a non-principal axis. This unstable rotation causes the rotation axis to drift or flip over time despite the absence of external forces. Note how the character flips which direction they're facing similar to how a [tennis racket](https://en.wikipedia.org/wiki/Tennis_racket_theorem) might rotate.
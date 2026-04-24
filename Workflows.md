# Workflows

## Multiple Mass Collections

<img width="1403" alt="multimass1" src="https://github.com/user-attachments/assets/711c60f8-a31d-41bb-bd6d-517ef4e21fee" />
<img width="437" height="166" alt="multimass2" src="https://github.com/user-attachments/assets/8027469e-c588-45bb-9a0d-ff29edeff78a" />

A Mass Object Group can have more than one Mass Collection. Use this when you want to have your character carry or let go of things that have mass. Here, the character is holding on to a heavy sledgehammer, which is split into Mass Objects with different densities. Change the influence of the Mass Collection as needed to affect the Center of Mass. Holding on to the sledgehammer has an effect on the character's Center of Mass and they will have to shift their position slightly to stay in balance while holding it.

## Mass Object Distribution

<img width="229" alt="mass1" src="https://github.com/user-attachments/assets/0aba684e-0eee-45b3-90da-6e2e4e809bae" />
<img width="229" alt="mass2" src="https://github.com/user-attachments/assets/796008d5-1d9f-4f32-b21d-5757cb6f5012" />

Mass objects are assumed to be spheres with volumes equal to each respective mass object's calculated volume. Here, a sledgehammer consists of only two mass objects, and so for physics calculations, it is assumed to be two spheres.

<img width="229" alt="mass3" src="https://github.com/user-attachments/assets/c72abc6a-62c7-46fb-b391-fb8ff9336b70" />
<img width="229" alt="mass4" src="https://github.com/user-attachments/assets/88e7d02e-2d7c-4c46-9cd9-f7ea2c3a3a1b" />

By splitting the object into smaller shapes, generally equal in all dimensions, the object can be better represented in physics calculations.

Rotation during the baked ballistics arc will still generally look fine if you don't do this, but it can make a noticeable difference in some cases, such as where the object/character will have a lopsided moment of inertia tensor, which will change how it spins.

## Jump Example

1. Once you have a plan for how you want the jump to go, animate the anticipation for the jump, up to the very last frame that the character will be touching the ground. You'll likely make tweaks after this, so it doesn't have to be polished yet.

<img width="519" alt="jump1" src="https://github.com/user-attachments/assets/5aea39d0-826a-45a2-95e2-b64d96bd26c3" />

2. Jump to the last frame where the character will be touching the ground. Set Start Point for the ballistics ruler to the character's center of mass at that frame, and the reference point to your intended destination. Set the starting and ending frame range for the intended period of the ballistics arc. If you intend to use physics based rotation, make sure the root bone has a keyframe set for its rotation at that frame, as that will be used as the start of the rotation during the ballistics arc.

<img width="531" alt="jump2" src="https://github.com/user-attachments/assets/c27d787a-d083-40c9-a955-bce5b88ec44a" />

Tweak your anticipation animation so that your character's center of mass flows smoothly into the ballistics arc. Using the Center of Mass Motion Path feature can help with this.

<img width="531" alt="jump2b" src="https://github.com/user-attachments/assets/86f51c9a-f10f-4c4e-bc61-64c32c9231e4" />

3. Bake the ballistics arc. Experiment with time of flight and initial angular velocity settings and re-bake until the initial rotation looks right.

<img width="460" height="501" alt="jump3" src="https://github.com/user-attachments/assets/5927efec-96c4-4300-9604-04b1def90440" />

4. Animate the midair pose of the character to manipulate the speed of the character's rotation. Poses like curling up to make them spin faster, or straighten up to spin slower. Whenever you make a change in the animation during the ballistics arc, it's important to re-bake, as any change in the pose will move the Center of Mass away from the arc. Re-baking will re-align the character's center of mass with the arc, as well as take into account any changes in rotation speed that happens with the pose's change in moment of inertia. Experiment with the timing of the poses, re-baking until you have the character rotated just the way you want when they hit their destination. If you're working with high speeds and long simulation times, you should use a higher amount of physics substeps during baking for more accuracy.

<img width="471" alt="jump4" src="https://github.com/user-attachments/assets/52244eb5-a736-4eae-a5a1-18b7bd7f8c80" />

5. Finish the jump with the landing animation.

<img width="466" alt="jump5" src="https://github.com/user-attachments/assets/f78558d4-0a82-4db1-a533-68749df5711c" />
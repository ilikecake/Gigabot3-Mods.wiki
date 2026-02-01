This part holds the cable chain as it transitions from moving on Y and X. In the Re3D model, this part is named `[11092] GB3+ XY Upright, Rev12`.

<img width="800" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/c595d458ee19787b9dd727a5c959b92b606494cb/XY%20Upright/XY_Upright_Original.jpg" />

(The blue part in the above image)

This part is attached to the bridge rail at the bottom, and holds the cable chain at the top. This is a cantilever of ~8", and there was a bit of movement in the part as the gantry moved. To fix this, I modified the upright to attach to the top of the X-axis motor. Because these motors get pretty hot, I used a metal attachment bracket.

## Parts List

Aside from the new printed part, you will need some hardware:

| Part  | Image | Quantity | 
| ------------- | ------------- | ------------- |
| [Motor Mount](https://www.amazon.com/dp/B09QMGVX45)  | <img height="100" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/88be52f94a5a9e28565610b7d46eb5208ce6ed84/XY%20Upright/Motor_top_mount.jpg" /> | 1 |
| [M3 Heat Set Inserts](https://www.mcmaster.com/94180A331/)  | <img height="100" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/b0a7be531acd26db40dde1416a869f4700ce914e/XY%20Upright/Heat_set_insert.jpg" />  | 5 |
| [M5 BHCS, 20mm Length](https://www.mcmaster.com/92095A214/) | <img height="100" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/662af2b9bce19df1318a88e7db50801b2aecb594/XY%20Upright/M5_BHCS_20mm.jpg" /> | 2 |
| [M4 FHMS, 20mm Length](https://www.mcmaster.com/92125A198/) | <img height="100" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/806e074d3fb9b2988777d7d06ab696ebb45f7fe5/XY%20Upright/M4_FHMS_20mm.jpg" /> | 2 |
| [M4 Hex Nut](https://www.mcmaster.com/91828A231/) | <img height="100" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/5e4a1281c76c47480e08fd526d4b2aa0fb432dc7/XY%20Upright/Hex_nut.jpg" /> | 2 |
| [M3 SHCS, 65mm Length](https://www.mcmaster.com/91292A315/) | <img height="100" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/c362a43ba1e98f2a67a87e473bdbbdc87862f9c6/XY%20Upright/M3_SHCS_long.jpg" /> | 2 |
| [M3 SHCS, 60mm Length](https://www.mcmaster.com/91292A267/) | <img height="100" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/c362a43ba1e98f2a67a87e473bdbbdc87862f9c6/XY%20Upright/M3_SHCS_long.jpg" /> | 2 |
| [M3 Flat Washer](https://www.mcmaster.com/93475A210/) | <img height="100" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/67e897b5534c65c7271864e6a6774a2a96c35cc7/XY%20Upright/Flat_washer.jpg" /> | 2 |
| [M3 Spring Lock Washer](https://www.mcmaster.com/92148A150/) | <img height="100" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/67e897b5534c65c7271864e6a6774a2a96c35cc7/XY%20Upright/Spring_lock_washer.jpg" /> | 2 |

Note: you can skip buying the M3x60mm screws and instead cut down two of the M3x65mm screws.

## Assembly

A general set of steps to replace the upright is shown below.

### Remove the old upright.
1. Remove the M3 Screws holding the cable chain to the upright. Keep these around, we will reuse them.
1. Unplug the motor and limit switch. Move the wires out of the way of the upright. Depending on how they are routed, you will probably need to pull them up into the drag chain.
1. Remove the two screws holding the old bracket at the bridge rail and remove the old bracket. These screws will not be reused.

### Prepare the new upright
1. Print the new upright. [stl](https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/GB3%2B%20XY%20Upright%20-%20Modified.STL) [step](https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/GB3%2B%20XY%20Upright%20-%20Modified.STEP) [solidworks](https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/GB3%2B%20XY%20Upright%20-%20Modified.SLDPRT). The part should be printable without support as long as your printer is okay at bridging. I used PLA for this part, but if you intend to print high temperature stuff, you might want to use ABS.

1. install the 5 heat set inserts into the holes as shown.

   [<img height="200" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/Install_heatset.jpg"/>](https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/Install_heatset.jpg)

1. Push the two M4 nuts through the back of the part and slide them down so that they are visible in the slots.

   [<img height="200" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/Install_M4_nut.jpg"/>](https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/Install_M4_nut.jpg)

### Install the new upright.
1. Remove the four screws from the top of the motor. These screws were very stuck for me and I needed to use an impact driver to get them out. You can discard these screws, they are not used anymore.

   [<img height="200" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/Remove_XY_motor_screws.jpg"/>](https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/Remove_XY_motor_screws.jpg)

1. You may have a better time reattaching the wires at this step. As long as you have a bit of slack in the wires so that they don't get in the way too much. Push the wires through the bottom of the drag chain in the fourth hole from the end. The wires then go through the hole on the upright part.

   [<img height="200" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/Wire_routing.jpg"/>](https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/Wire_routing.jpg)

1. Loosely install the motor top mount. Place the motor top mount on the top of the motor. Insert the four M3 SHCS into the four holes in the mount. The longer screws should go on the taller part of the mount. Start threading them into the motor, but don't tighten them yet. In my case, I used a washer and lock washer on the two shorter screws because they ended up a tiny bit too long and bottomed out. If the screws go all the way in without the washers, they are not needed.

   [<img height="200" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/Install_motor_mount.jpg"/>](https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/Install_motor_mount.jpg)

1. Install the two M5 BHCS into the new upright and set it against the bridge rail. Start threading the screws into the t-nuts in the rail. Don't tighten them all the way yet.
1. Position the new upright in its final location. It should be a bit loose still, so you should be able to move it a bit to get it into its final location. The bottom should be flat against the side of the bridge rail, the part should be roughly centered between the two small tabs on the motor mount.
1. Install the two M4 FHMS through the motor mount into the side of the upright. The two screws should thread into the nuts that are in the slots on the side of the upright. You may need to move the nuts up and down a bit to get the threads to engage.

   [<img height="200" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/Install_M4_screws.jpg" />](https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/Install_M4_screws.jpg)

1. Tighten all the screws. Start with the two M5 at the bottom that go to the bridge rail, then tighten the two M4 FHMS and the four M3 SHCS. Make these snug, but don't crank down to hard on them or you will break the plastic.
1. Reinstall the drag chain. The new upright has three holes to mount the X-axis drag chain instead of two on the old bracket. You may use a third M3x25mm BHCS to secure the drag chain, or just use the two that we removed before.
1. If you didn't reattach the wires to the limit switch and motor, do that now. There is a ziptie mount point to allow you to secure the wires to the upright.
1. Done!

[<img height="200" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/Final_1.jpg" />](https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/Final_1.jpg)
[<img height="200" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/Final_2.jpg" />](https://github.com/ilikecake/Gigabot3-Mods/blob/main/XY%20Upright/Final_2.jpg)
   

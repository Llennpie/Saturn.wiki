This guide is an extension of [Creating Models](https://github.com/Llennpie/Saturn/wiki/DEV:-Creating-Models) and covers Saturn-exclusive switch commands that can be applied to custom models.

### ***NOTE: This guide assumes you have prior knowledge of Blender and Fast64 - if you're new to that sort of thing, I highly recommend [watching a YouTube tutorial](https://www.youtube.com/watch?v=D-ZQsYedBt8) and familiarizing yourself with the process.***

***

## [Switch] Animation

- ***func:*** `saturn_switch_anim`
- ***param:*** `# of frames`

This switch function cycles between switch options at a fixed rate, similar to scrolling textures and Mario's blinking loop. On models, this can be utilized to create animated textures, moving meshes, or more technical blinking animations.

**Parameter** should be set to the number of frames in the animation, **including your default material**. *In the below example, there are 4 frames and materials in total - 0coin, 1coin, 2coin and 3coin.*

![image](https://user-images.githubusercontent.com/44985633/226734136-2220412e-9b6f-4751-a390-4aefa919c09b.png)
<img src="https://cdn.discordapp.com/attachments/833759041096384573/1087835852182388797/ezgif-5-cb77f6c346.gif" />

***

## MComp+ Bone

- ***name:*** `GEO_MCOMP_EXTRA`

This is a `GEO_DISPLAYLIST` command that switches to a `GEO_ANIMATED_PART` when a custom animation JSON is active and playing. On models, this can be utilized to add new bones to an armature without recreating the intended animations and tampering with the bone order.

![image](https://user-images.githubusercontent.com/44985633/226735068-e193e188-e591-420b-bc43-3a3d6cf6688b.png)
<img src="https://cdn.discordapp.com/attachments/833759041096384573/1087840070796595400/ezgif-5-9baa8bc63d.gif" />


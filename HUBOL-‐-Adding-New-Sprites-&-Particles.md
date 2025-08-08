Click [here](https://github.com/haven1433/HexManiacAdvance/wiki/Haven's-Unofficial-Build-Of-Leon's-Dynamic-Pokemon-Expansion---Complete-FireRed-Upgrade-Rombase) for HUBOL's main page. HUBOL is short for "Haven's Unofficial Build of Leon's dynamic Pokémon expansion." 

Credits: DontJoelMe - OceanBlue

# Prologue
Before you get started, it is important to know that each sprite has specific data information that must be identical to other sprites of the same size.

First and foremost, before doing **ANYTHING** in HMA, always remember to make a backup of your file in case you accidently do something wrong and need to restart.

Open HMA and go to `graphics.overworld.sprites`.
Click on a sprite that will be the same size as the one you are wanting to upload and acknowledge the:
- Length
- Sizedraw
- Distribution

Every sprite must have these numbers be identical to sprites of the same size. Below are screenshots highlighting what those numbers are: 

| 16x16 | 16x32 | 32x32 |
| - | - | - |
| <img width="229" height="253" alt="image" src="https://github.com/user-attachments/assets/f4851d06-8a3d-4289-9a78-ebecc6a36ce1" align="top" /> | <img width="242" height="305" alt="image" src="https://github.com/user-attachments/assets/2b5926b4-d615-4578-9884-4f8a59e487f5" /> | <img width="238" height="298" alt="image" src="https://github.com/user-attachments/assets/2516aae4-23af-4010-b0d9-277bb1434743" /> |

Notice that the length is half of the product of the width and height: `length = width * height / 2`.

# Steps
## Step 1
Go to graphics.overworld.palettes and scroll all the way down until you see `<null>`.

<img width="638" height="363" alt="image" src="https://github.com/user-attachments/assets/d0e0e94f-416d-4f95-aaa7-3dc8202d8424" />

It is **extremely important** to know that the <null> palette MUST remain there. You CANNOT replace/delete this palette, or your game will BREAK. 

<img width="620" height="80" alt="image" src="https://github.com/user-attachments/assets/9ce4ea1c-eebe-407f-847a-4470eec0fbb3" />

## Step 2
Click on the `<null>` palette, and on the left side, click "Add 1 New."

<img width="550" height="369" alt="image" src="https://github.com/user-attachments/assets/3e4e9fe0-dbda-4a37-82df-1972351b91b0" />

This will now generate a SECOND `<null>` palette. Click on the one above it. The _second to last_ `<null>` palette is safe to edit, and this is where your new palette will go. 

<img width="659" height="155" alt="image" src="https://github.com/user-attachments/assets/de1e2da6-6483-4605-8631-a25640382b0e" />

## Step 3
On the left, change the palette ID to the next number that is in corresponding order with the previous palettes. You should see the number update on the right.

<img width="742" height="226" alt="image" src="https://github.com/user-attachments/assets/afd4a501-2509-4319-bc05-8d23657c7c9f" />

Your new palette will populate with all black colors. You do not need to manually add your colors at this time. The colors to this palette will automatically update properly a few steps from now.

<img width="554" height="230" alt="image" src="https://github.com/user-attachments/assets/e7dd34c4-9b2f-494c-9d68-05745921a1f0" />

## Step 4
Copy the pallet ID to the palette you just created. In this case, the number is 0x1164. You will need this.

## Step 5

Go back to `graphics.overworld.sprites`, and locate a sprite that you want to completely replace with your new sprite.

<img width="912" height="489" alt="image" src="https://github.com/user-attachments/assets/0b5a03a7-9711-4dfa-a8da-5fb6977a997d" />

If you will be changing the sprite size, you will adjust the width and height here:

<img width="238" height="274" alt="image" src="https://github.com/user-attachments/assets/c271653f-76d4-4eab-9430-f97a92ae4aeb" />

For this example, it will be updated to 32x32. This will make the sprite on the bottom break visually, but don't worry about that for now.

<img width="256" height="329" alt="image" src="https://github.com/user-attachments/assets/4cb09e6a-17ed-45b4-8dd3-d777dd00b858" />

This is also the time where you want to update the numbers from the beginning of this tutorial. In this case, they changed the `3A379C` to `3A37F0`. **(If the number is already correct, just leave it.)**



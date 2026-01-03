# 🌄 Title Screen Panoramas

Panoramas are the rotating background images displayed on the Minecraft title screen. They are made up of six square images arranged as the faces of a cube surrounding the camera.

Each image represents a different viewing direction and must be exactly 1024 × 1024 pixels. Any other resolution will not load correctly.

---

# Panorama Structure

A panorama consists of six images, each corresponding to one face of a cube:

| File Name        | Direction |
|------------------|-----------|
| panorama_0.png   | North     |
| panorama_1.png   | East      |
| panorama_2.png   | South     |
| panorama_3.png   | West      |
| panorama_4.png   | Up        |
| panorama_5.png   | Down      |


> Note: The images do not need to match real-world compass directions. What matters is that each image is rotated exactly 90° relative to the previous one.
<br>
<br>

# Rotation & Alignment Rules

Side images (panorama_0 through panorama_3) must each be rotated exactly 90 degrees from the last.

The up (panorama_4) and down (panorama_5) images must match the rotation of panorama_0.

Incorrect rotation will cause visible seams or distorted motion when the panorama rotates in-game.
<br>
<br>

# Resolution Requirements

Required resolution: 1024 × 1024

Aspect ratio: 1:1

File format: .png

Any alteration from these requirements may result in improper scaling, visual distortion, the panorama failing to load, or in most cases the entire resource pack refusing to load.
<br>
<br>

# How To Guide

## 1. Create a Dedicated Minecraft Instance

Create a new Minecraft instance and set the game resolution to `1024 × 1024`. A square resolution is required, however other resolutions like `1440 x 1440` do work. `1024 x 1024` is always recommended to avoid any conflictions.
<img width="518" height="537" alt="image" src="https://github.com/user-attachments/assets/29555e3c-6eec-4db8-9ffd-102a1ea05de0" />

> Note: The Minecraft version does not matter, but it is recommended to use the same version as the world you are capturing.
<br>

## 2. Prepare the World

Open the world you want to use for the panorama.

Recommended setup:
* Make a copy of the world.
* Enable cheats to simplify positioning and camera control.
* Move to the exact location you want to appear at the center of the panorama.
<br>

## 3. Locate the Screenshot Folder

Before taking any screenshots:

### WINDOWS

* Press Win + R
* Type %appdata%
* Open the .minecraft folder
* Open the screenshots folder
* Keep this folder open. All screenshots will appear here immediately after capture.

### MAC

* Open Finder
* In the top menu bar, click **Go**
* Hold the option key 
  → Library will appear in the menu
* Click Library
* Navigate to `Application Support/minecraft/screenshots`
* Keep this folder open All screenshots will appear here immediately after capture. 
<br>

## 4. Freeze the Environment

To prevent any movement inconsistencies, run the following command:

/tick freeze
(Recommended for newer versions)

OR, for **older versions:**

`/gamerule doDaylightCycle false`

`/gamerule doWeatherCycle false` 

Additionally in older versions remove or disable nearby mobs to prevent movement in the images.
<br>

## 5. Configure Camera Settings

Before taking screenshots, open Settings and set the Field of View (FOV) to exactly 90. This is critical for proper panorama projection.
<br>

## 6. Capture the Side Images

Stand on the exact block where the panorama should originate.
Do not move from this position at any point.

#### North (panorama_0)

Run:
`/tp @s ~ ~ ~ 0 0`

Take a screenshot using F2. You will see this in chat
<img width="735" height="31" alt="image" src="https://github.com/user-attachments/assets/3d8dd7f6-0e19-4055-b133-0b01897e92b1" />
Rename the image to:
panorama_0

#### East (panorama_1)

Run:
`/tp @s ~ ~ ~ 90 0`

Take a screenshot.
Rename it:
panorama_1

#### South (panorama_2)

Run:
`/tp @s ~ ~ ~ 180 0`

Take a screenshot.
Rename it:
panorama_2

#### West (panorama_3)

Run:
`/tp @s ~ ~ ~ 270 0`

Take a screenshot.
Rename it:
panorama_3
<br>

#### 7. Capture the Vertical Images

These images must match the rotation of panorama_0.

#### Up (panorama_4)

Run:
`/tp @s ~ ~ ~ 0 -90`

Take a screenshot.
Rename it:
panorama_4

#### Down (panorama_5)

Run:
`/tp @s ~ ~ ~ 0 90`

Take a screenshot.
Rename it:
panorama_5
<br>

### 8. Add Images to the Resource Pack

You may:

Download a panorama template from the [here](https://github.com/Nycto9648/PackExamples/tree/main/Panorama%20Example), or navigate to `assets/minecraft/textures/gui/title/background` in your own resource pack.

Paste all six panorama images into the folder located at `assets/minecraft/textures/gui/title/background`.
<br>

### 9. Verify In-Game

Apply the resource pack in Minecraft.

Confirm the panorama rotates smoothly with no seams or distortion.

Common Mistakes

* Using an incorrect resolution (must be 1024 × 1024)
* Moving between screenshots
* Incorrect FOV value
* Misaligned up or down images
* Incorrect file names
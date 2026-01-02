# 🌄 Title Screen Panoramas

Panoramas are the rotating background images displayed on the Minecraft title screen. They are made up of six square images arranged as the faces of a cube surrounding the camera.

Each image represents a different viewing direction and must be exactly 1024 × 1024 pixels. Any other resolution will not load correctly.

---
<br>
<br>
<br>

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
<br>

# Rotation & Alignment Rules

Side images (panorama_0 through panorama_3) must each be rotated exactly 90 degrees from the last.

The up (panorama_4) and down (panorama_5) images must match the rotation of panorama_0.

Incorrect rotation will cause visible seams or distorted motion when the panorama rotates in-game.

🖼️ Resolution Requirements

Required resolution: 1024 × 1024

Aspect ratio: 1:1

File format: .png

Any deviation from these requirements may result in:

Improper scaling

Visual distortion

The panorama failing to load

📌 Visual Reference

A correctly assembled panorama layout forms a seamless 360° background, with each image connecting cleanly to the next and maintaining consistent orientation across all faces.

✅ Best Practices

Capture all images from the same camera position

Disable camera tilt when capturing side images

Use consistent lighting and exposure

Verify rotations before exporting final files

Always test the panorama in-game before release

❗ Common Mistakes

Using non-square images

Incorrect image rotation

Mismatched top and bottom orientation

Using resolutions other than 1024 × 1024
<html>
<body>
<!--StartFragment--><h1 data-start="271" data-end="298">🌄 Title Screen Panoramas</h1>
<p data-start="300" data-end="488">Panoramas are the <strong data-start="318" data-end="348">rotating background images</strong> displayed on the Minecraft title screen. They are composed of <strong data-start="411" data-end="432">six square images</strong> arranged as the faces of a cube surrounding the camera.</p>
<p data-start="490" data-end="631">Each image represents a different viewing direction and <strong data-start="546" data-end="584">must be exactly 1024 × 1024 pixels</strong>. Any other resolution will not load correctly.</p>
<hr data-start="633" data-end="636">
<h2 data-start="638" data-end="662">📁 Panorama Structure</h2>
<p data-start="664" data-end="744">A panorama consists of <strong data-start="687" data-end="701">six images</strong>, each corresponding to one face of a cube:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
File Name | Direction
-- | --
panorama_0.png | North
panorama_1.png | East
panorama_2.png | South
panorama_3.png | West
panorama_4.png | Up
panorama_5.png | Down

</div></div>
<blockquote data-start="966" data-end="1135">
<p data-start="968" data-end="1135">The images do <strong data-start="982" data-end="989">not</strong> have to be aligned to real-world compass directions.<br data-start="1042" data-end="1045">
What matters is that <strong data-start="1068" data-end="1134">each image is rotated exactly 90° relative to the previous one</strong>.</p>
</blockquote>
<hr data-start="1137" data-end="1140">
<h2 data-start="1142" data-end="1174">🧭 Rotation &amp; Alignment Rules</h2>
<ul data-start="1176" data-end="1444">
<li data-start="1176" data-end="1255">
<p data-start="1178" data-end="1255">Each side image (<code data-start="1195" data-end="1200">0–3</code>) must be rotated <strong data-start="1218" data-end="1240">exactly 90 degrees</strong> from the last.</p>
</li>
<li data-start="1256" data-end="1355">
<p data-start="1258" data-end="1355">The <strong data-start="1262" data-end="1354">up (<code data-start="1268" data-end="1280">panorama_4</code>) and down (<code data-start="1292" data-end="1304">panorama_5</code>) images must match the rotation of <code data-start="1340" data-end="1352">panorama_0</code></strong>.</p>
</li>
<li data-start="1356" data-end="1444">
<p data-start="1358" data-end="1444">Incorrect rotation will result in visible seams or distorted movement during rotation.</p>
</li>
</ul>
<hr data-start="1446" data-end="1449">
<h2 data-start="1451" data-end="1481">🖼️ Resolution Requirements</h2>
<ul data-start="1483" data-end="1699">
<li data-start="1483" data-end="1523">
<p data-start="1485" data-end="1523"><strong data-start="1485" data-end="1509">Required resolution:</strong> <code data-start="1510" data-end="1523">1024 × 1024</code></p>
</li>
<li data-start="1524" data-end="1554">
<p data-start="1526" data-end="1554">Aspect ratio must be <strong data-start="1547" data-end="1554">1:1</strong></p>
</li>
<li data-start="1555" data-end="1576">
<p data-start="1557" data-end="1576">File format: <code data-start="1570" data-end="1576">.png</code></p>
</li>
<li data-start="1577" data-end="1699">
<p data-start="1579" data-end="1627">Any deviation from these requirements may cause:</p>
<ul data-start="1630" data-end="1699">
<li data-start="1630" data-end="1648">
<p data-start="1632" data-end="1648">Improper scaling</p>
</li>
<li data-start="1651" data-end="1670">
<p data-start="1653" data-end="1670">Visual distortion</p>
</li>
<li data-start="1673" data-end="1699">
<p data-start="1675" data-end="1699">Panorama failing to load</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1701" data-end="1704">
<h2 data-start="1706" data-end="1728">📌 Visual Reference</h2>
<p data-start="1730" data-end="1791">Below is an example of a correctly assembled panorama layout:</p>
&lt;img width="1914" height="1004" alt="Panorama layout example" src="https://github.com/user-attachments/assets/b8f1af9e-d665-48c9-b167-21f7d5a3d488" /&gt;
<p data-start="1945" data-end="2030">This example demonstrates how each image connects to form a seamless 360° background.</p>
<hr data-start="2032" data-end="2035">
<h2 data-start="2037" data-end="2056">✅ Best Practices</h2>
<ul data-start="2058" data-end="2291">
<li data-start="2058" data-end="2112">
<p data-start="2060" data-end="2112">Capture all images from the <strong data-start="2088" data-end="2112">same camera position</strong></p>
</li>
<li data-start="2113" data-end="2161">
<p data-start="2115" data-end="2161">Disable camera tilt when capturing side images</p>
</li>
<li data-start="2162" data-end="2200">
<p data-start="2164" data-end="2200">Use consistent lighting and exposure</p>
</li>
<li data-start="2201" data-end="2248">
<p data-start="2203" data-end="2248">Verify rotations before exporting final files</p>
</li>
<li data-start="2249" data-end="2291">
<p data-start="2251" data-end="2291">Test the panorama in-game before release</p>
</li>
</ul>
<hr data-start="2293" data-end="2296">
<h2 data-start="2298" data-end="2318">❗ Common Mistakes</h2>
<ul data-start="2320" data-end="2461">
<li data-start="2320" data-end="2347">
<p data-start="2322" data-end="2347">Using non-square images</p>
</li>
<li data-start="2348" data-end="2376">
<p data-start="2350" data-end="2376">Incorrect image rotation</p>
</li>
<li data-start="2377" data-end="2414">
<p data-start="2379" data-end="2414">Mismatched top/bottom orientation</p>
</li>
<li data-start="2415" data-end="2461">
<p data-start="2417" data-end="2461">Using resolutions other than <code data-start="2446" data-end="2459">1024 × 1024</code></p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>
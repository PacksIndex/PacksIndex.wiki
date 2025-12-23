<html>
<body>
<!--StartFragment--><h1 data-start="223" data-end="288">📘 <code data-start="228" data-end="241">pack.mcmeta</code> – Complete Technical Overview (1.6 → 1.21.10+)</h1>
<p data-start="290" data-end="543">The <code data-start="294" data-end="307">pack.mcmeta</code> file is the <strong data-start="320" data-end="347">mandatory metadata root</strong> for all <strong data-start="356" data-end="374">resource packs</strong> and <strong data-start="379" data-end="393">data packs</strong> in Minecraft.<br data-start="407" data-end="410">
If this file is missing, malformed, or incompatible, the pack <strong data-start="472" data-end="489">will not load</strong>, regardless of how perfect the rest of the files are.</p>
<hr data-start="545" data-end="548">
<h2 data-start="550" data-end="577">Purpose of <code data-start="564" data-end="577">pack.mcmeta</code></h2>
<ul data-start="579" data-end="818">
<li data-start="579" data-end="624">
<p data-start="581" data-end="624">Declares a folder as a valid Minecraft pack</p>
</li>
<li data-start="625" data-end="660">
<p data-start="627" data-end="660">Defines <strong data-start="635" data-end="660">version compatibility</strong></p>
</li>
<li data-start="661" data-end="703">
<p data-start="663" data-end="703">Controls <strong data-start="672" data-end="703">pack description formatting</strong></p>
</li>
<li data-start="704" data-end="738">
<p data-start="706" data-end="738">Enables <strong data-start="714" data-end="738">language definitions</strong></p>
</li>
<li data-start="739" data-end="775">
<p data-start="741" data-end="775">Enables <strong data-start="749" data-end="775">multi-version overlays</strong></p>
</li>
<li data-start="776" data-end="818">
<p data-start="778" data-end="818">Acts as the <strong data-start="790" data-end="818">pack schema version gate</strong></p>
</li>
</ul>
<p data-start="820" data-end="882">Minecraft reads <code data-start="836" data-end="849">pack.mcmeta</code> <strong data-start="850" data-end="860">before</strong> loading <em data-start="869" data-end="874">any</em> assets.</p>
<hr data-start="884" data-end="887">
<h2 data-start="889" data-end="919">File Rules (Non-Negotiable)</h2>
<ul data-start="921" data-end="1133">
<li data-start="921" data-end="966">
<p data-start="923" data-end="966">File name <strong data-start="933" data-end="952">must be exactly</strong> <code data-start="953" data-end="966">pack.mcmeta</code></p>
</li>
<li data-start="967" data-end="1012">
<p data-start="969" data-end="1012">Must be located in the <strong data-start="992" data-end="1000">root</strong> of the pack</p>
</li>
<li data-start="1013" data-end="1037">
<p data-start="1015" data-end="1037">Must be <strong data-start="1023" data-end="1037">valid JSON</strong></p>
</li>
<li data-start="1038" data-end="1068">
<p data-start="1040" data-end="1068">Must be encoded in <strong data-start="1059" data-end="1068">UTF-8</strong></p>
</li>
<li data-start="1069" data-end="1099">
<p data-start="1071" data-end="1099">Must contain a <code data-start="1086" data-end="1092">pack</code> object</p>
</li>
<li data-start="1100" data-end="1133">
<p data-start="1102" data-end="1133">Must contain <code data-start="1115" data-end="1133">pack.pack_format</code></p>
</li>
</ul>
<p data-start="1135" data-end="1172">One error = pack ignored or disabled.</p>
<hr data-start="1174" data-end="1177">
<h2 data-start="1179" data-end="1197">Basic Structure</h2>
<pre class="overflow-visible! px-0!" data-start="1199" data-end="1291"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="@w-xl/main:top-9 sticky top-[calc(--spacing(9)+var(--header-height))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"pack"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
    </span><span><span class="hljs-attr">"pack_format"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">15</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"description"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"My Resource Pack"</span></span><span>
  </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1293" data-end="1328">This is the <strong data-start="1305" data-end="1327">minimum valid file</strong>.</p>
<hr data-start="1330" data-end="1333">
<h1 data-start="1335" data-end="1358">📂 Root-Level Objects</h1>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Key | Required | Purpose
-- | -- | --
pack | ✅ | Core metadata
language | ❌ | Custom language definitions
overlays | ❌ | Multi-version asset routing

</div></div>
<hr data-start="3494" data-end="3497">
<h2 data-start="3499" data-end="3524">Language File Location</h2>
<pre class="overflow-visible! px-0!" data-start="3526" data-end="3578"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="@w-xl/main:top-9 sticky top-[calc(--spacing(9)+var(--header-height))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="language-xml">assets/<span class="hljs-tag">&lt;<span class="hljs-name">namespace</span></span></span></span><span>&gt;/lang/</span><span><span class="hljs-tag">&lt;<span class="hljs-name">language_code</span></span></span><span>&gt;.json
</span></span></code></div></div></pre>
<p data-start="3580" data-end="3588">Example:</p>
<pre class="overflow-visible! px-0!" data-start="3589" data-end="3629"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="@w-xl/main:top-9 sticky top-[calc(--spacing(9)+var(--header-height))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>assets/minecraft/lang/en_us.json
</span></span></code></div></div></pre>
<hr data-start="3631" data-end="3634">
<h1 data-start="3636" data-end="3670">🧩 The <code data-start="3645" data-end="3655">overlays</code> Object (1.20+)</h1>
<p data-start="3672" data-end="3724">Allows <strong data-start="3679" data-end="3723">multiple <code data-start="3690" data-end="3703">pack_format</code>s in a single pack</strong>.</p>
<p data-start="3726" data-end="3734">Used to:</p>
<ul data-start="3735" data-end="3829">
<li data-start="3735" data-end="3772">
<p data-start="3737" data-end="3772">Support multiple Minecraft versions</p>
</li>
<li data-start="3773" data-end="3797">
<p data-start="3775" data-end="3797">Avoid duplicated packs</p>
</li>
<li data-start="3798" data-end="3829">
<p data-start="3800" data-end="3829">Version-gate breaking changes</p>
</li>
</ul>
<hr data-start="3831" data-end="3834">
<h2 data-start="3836" data-end="3856">Overlay Structure</h2>
<pre class="overflow-visible! px-0!" data-start="3858" data-end="4056"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="@w-xl/main:top-9 sticky top-[calc(--spacing(9)+var(--header-height))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-attr">"overlays"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"entries"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
    </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"formats"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-number">15</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"directory"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"overlays/1_20"</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"formats"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-number">18</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-number">22</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"directory"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"overlays/1_20_2_plus"</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span>
  </span><span><span class="hljs-punctuation">]</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="4058" data-end="4061">
<h3 data-start="4063" data-end="4084">How Overlays Work</h3>
<ul data-start="4086" data-end="4239">
<li data-start="4086" data-end="4130">
<p data-start="4088" data-end="4130">Minecraft checks the current <code data-start="4117" data-end="4130">pack_format</code></p>
</li>
<li data-start="4131" data-end="4168">
<p data-start="4133" data-end="4168">If it matches an entry in <code data-start="4159" data-end="4168">formats</code></p>
</li>
<li data-start="4169" data-end="4205">
<p data-start="4171" data-end="4205">Assets are loaded from <code data-start="4194" data-end="4205">directory</code></p>
</li>
<li data-start="4206" data-end="4239">
<p data-start="4208" data-end="4239">Base pack assets are overridden</p>
</li>
</ul>
<p data-start="4241" data-end="4286">Overlay folders mirror normal pack structure.</p>
<hr data-start="4288" data-end="4291">
<h2 data-start="4293" data-end="4318">Overlay Folder Example</h2>
<pre class="overflow-visible! px-0!" data-start="4320" data-end="4389"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="@w-xl/main:top-9 sticky top-[calc(--spacing(9)+var(--header-height))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>overlays/
 └── 1_20/
     └── assets/
         └── minecraft/
</span></span></code></div></div></pre>
<hr data-start="4391" data-end="4394">
<h1 data-start="4396" data-end="4429">📦 Data Packs and <code data-start="4416" data-end="4429">pack.mcmeta</code></h1>
<p data-start="4431" data-end="4473">Data packs <strong data-start="4442" data-end="4458">also require</strong> <code data-start="4459" data-end="4472">pack.mcmeta</code>.</p>
<h3 data-start="4475" data-end="4496">Data Pack Example</h3>
<pre class="overflow-visible! px-0!" data-start="4497" data-end="4593"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="@w-xl/main:top-9 sticky top-[calc(--spacing(9)+var(--header-height))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"pack"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
    </span><span><span class="hljs-attr">"pack_format"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">26</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"description"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Void Casino Datapack"</span></span><span>
  </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<p data-start="4595" data-end="4692">⚠️ <strong data-start="4598" data-end="4659">Data pack <code data-start="4610" data-end="4623">pack_format</code> values differ from resource packs</strong><br data-start="4659" data-end="4662">
They are versioned separately.</p>
<hr data-start="4694" data-end="4697">
<h1 data-start="4699" data-end="4724">❌ Common Failure Causes</h1>
<ul data-start="4726" data-end="4887">
<li data-start="4726" data-end="4743">
<p data-start="4728" data-end="4743">Trailing commas</p>
</li>
<li data-start="4744" data-end="4766">
<p data-start="4746" data-end="4766">Smart quotes (<code data-start="4760" data-end="4765">“ ”</code>)</p>
</li>
<li data-start="4767" data-end="4783">
<p data-start="4769" data-end="4783">Wrong encoding</p>
</li>
<li data-start="4784" data-end="4809">
<p data-start="4786" data-end="4809">Incorrect <code data-start="4796" data-end="4809">pack_format</code></p>
</li>
<li data-start="4810" data-end="4840">
<p data-start="4812" data-end="4840">File named <code data-start="4823" data-end="4840">pack.mcmeta.txt</code></p>
</li>
<li data-start="4841" data-end="4865">
<p data-start="4843" data-end="4865">Missing root placement</p>
</li>
<li data-start="4866" data-end="4887">
<p data-start="4868" data-end="4887">Invalid JSON arrays</p>
</li>
</ul>
<p data-start="4889" data-end="4933">Minecraft will <strong data-start="4904" data-end="4923">silently reject</strong> the pack.</p>
<hr data-start="4935" data-end="4938">
<h1 data-start="4940" data-end="4959">🧪 Advanced Usage</h1>
<ul data-start="4961" data-end="5121">
<li data-start="4961" data-end="4985">
<p data-start="4963" data-end="4985">Version-gated textures</p>
</li>
<li data-start="4986" data-end="5015">
<p data-start="4988" data-end="5015">Multi-version model systems</p>
</li>
<li data-start="5016" data-end="5048">
<p data-start="5018" data-end="5048">Language injection for servers</p>
</li>
<li data-start="5049" data-end="5080">
<p data-start="5051" data-end="5080">Modular packs for mod loaders</p>
</li>
<li data-start="5081" data-end="5121">
<p data-start="5083" data-end="5121">Dynamic branding via JSON descriptions</p>
</li>
</ul>
<hr data-start="5123" data-end="5126">
<h1 data-start="5128" data-end="5146">✅ Best Practices</h1>
<ul data-start="5148" data-end="5371">
<li data-start="5148" data-end="5189">
<p data-start="5150" data-end="5189">Use overlays instead of duplicate packs</p>
</li>
<li data-start="5190" data-end="5233">
<p data-start="5192" data-end="5233">Match <code data-start="5198" data-end="5211">pack_format</code> exactly when possible</p>
</li>
<li data-start="5234" data-end="5280">
<p data-start="5236" data-end="5280">Keep descriptions JSON-based for flexibility</p>
</li>
<li data-start="5281" data-end="5311">
<p data-start="5283" data-end="5311">Validate JSON before testing</p>
</li>
<li data-start="5312" data-end="5371">
<p data-start="5314" data-end="5371">Treat <code data-start="5320" data-end="5333">pack.mcmeta</code> as <strong data-start="5337" data-end="5355">infrastructure</strong>, not decoration</p>
</li>
</ul>
<hr data-start="5373" data-end="5376">
<h2 data-start="5378" data-end="5388">Summary</h2>
<p data-start="5390" data-end="5407"><code data-start="5390" data-end="5403">pack.mcmeta</code> is:</p>
<ul data-start="5408" data-end="5516">
<li data-start="5408" data-end="5429">
<p data-start="5410" data-end="5429">The <strong data-start="5414" data-end="5429">entry point</strong></p>
</li>
<li data-start="5430" data-end="5458">
<p data-start="5432" data-end="5458">The <strong data-start="5436" data-end="5458">compatibility gate</strong></p>
</li>
<li data-start="5459" data-end="5483">
<p data-start="5461" data-end="5483">The <strong data-start="5465" data-end="5483">version router</strong></p>
</li>
<li data-start="5484" data-end="5516">
<p data-start="5486" data-end="5516">The <strong data-start="5490" data-end="5516">reason your pack loads</strong></p>
</li>
</ul>
<p data-start="5518" data-end="5570">Everything else is optional.<br data-start="5546" data-end="5549">
This file is <strong data-start="5562" data-end="5569">not</strong>.</p><!--EndFragment-->
</body>
</html>
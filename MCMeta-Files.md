<html>
<body>
<!--StartFragment--><h1 dir="auto" node="[object Object]">📘 pack.mcmeta – The Root Metadata File</h1>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">pack.mcmeta is the root metadata definition file for all Minecraft resource packs and data packs.
It functions as the entry point, compatibility gate, and version router for the entire pack.
Minecraft evaluates pack.mcmeta before any assets, data, models, textures, or language files are read.
If this file is missing, invalid, or incompatible, the pack is rejected outright.</p>
<hr node="[object Object]">
<h3 dir="auto" node="[object Object]">Historical Context</h3>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">The pack.mcmeta file was introduced alongside the resource pack system in Minecraft 1.6 as a replacement for the older texture pack format. Its purpose was to:</p>
<ul dir="auto" node="[object Object]">
<li node="[object Object]">Provide forward-compatibility signaling</li>
<li node="[object Object]">Prevent silent corruption across versions</li>
<li node="[object Object]">Enable controlled evolution of asset schemas</li>
</ul>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Over time, pack.mcmeta evolved from a simple version marker into a multi-version dispatch system supporting overlays, localization, and structured text.</p>
<h3 dir="auto" node="[object Object]">Mandatory File Characteristics</h3>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">The following rules are absolute:</p>
<ul dir="auto" node="[object Object]">
<li node="[object Object]">File name must be exactly <span>pack.mcmeta</span></li>
<li node="[object Object]">Must exist in the root directory of the pack</li>
<li node="[object Object]">Must be valid JSON</li>
<li node="[object Object]">Must be encoded in UTF-8</li>
<li node="[object Object]">Must contain a top-level <span>pack</span> object</li>
<li node="[object Object]">Must define <span>pack.pack_format</span></li>
</ul>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Violation of any rule causes the pack to be ignored or disabled.</p>
<h3 dir="auto" node="[object Object]">Load Order and Validation</h3>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Minecraft processes packs in this order:</p>
<ul dir="auto" node="[object Object]">
<li node="[object Object]">Detect pack directory</li>
<li node="[object Object]">Parse pack.mcmeta</li>
<li node="[object Object]">Validate JSON structure</li>
<li node="[object Object]">Validate pack_format</li>
<li node="[object Object]">Resolve overlays</li>
<li node="[object Object]">Load assets and data</li>
</ul>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Failure at steps 2–4 aborts loading entirely.</p>
<h3 dir="auto" node="[object Object]">Top-Level JSON Structure</h3>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Valid root-level objects include:</p>
<ul dir="auto" node="[object Object]">
<li node="[object Object]"><span>pack</span> – Required. Core metadata and compatibility.</li>
<li node="[object Object]"><span>language</span> – Optional. Declares available language files.</li>
<li node="[object Object]"><span>overlays</span> – Optional. Enables multi-version asset routing.</li>
</ul>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">No other root keys are recognized.</p>
<h3 dir="auto" node="[object Object]"><strong node="[object Object]"><a href="https://github.com/Nycto9648/PacksIndex/wiki/pack.mcmeta?referrer=grok.com#the-pack-object" node="[object Object]" target="_blank" rel="noopener noreferrer nofollow">The pack Object</a></strong></h3>
<h3 dir="auto" node="[object Object]"><strong node="[object Object]"><a href="https://github.com/Nycto9648/PacksIndex/wiki/pack.mcmeta?referrer=grok.com#the-language-object" node="[object Object]" target="_blank" rel="noopener noreferrer nofollow">The language Object</a></strong></h3>
<h3 dir="auto" node="[object Object]"><strong node="[object Object]"><a href="https://github.com/Nycto9648/PacksIndex/wiki/pack.mcmeta?referrer=grok.com#the-overlays-object" node="[object Object]" target="_blank" rel="noopener noreferrer nofollow">The overlays Object</a></strong></h3>
<h3 dir="auto" node="[object Object]">pack.mcmeta in Data Packs</h3>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Data packs also require pack.mcmeta, but use different pack_format values.</p>
<blockquote dir="auto" node="[object Object]"><p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Note: Resource pack and data pack pack_format values are not interchangeable.</p></blockquote>
<h3 dir="auto" node="[object Object]">Error Conditions and Failure Modes</h3>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Common reasons packs fail to load:</p>
<ul dir="auto" node="[object Object]">
<li node="[object Object]">Invalid JSON syntax (e.g., trailing commas, smart quotes)</li>
<li node="[object Object]">Incorrect encoding</li>
<li node="[object Object]">Incorrect pack_format</li>
<li node="[object Object]">File named incorrectly</li>
<li node="[object Object]">pack.mcmeta placed in subdirectory</li>
<li node="[object Object]">Unsupported root keys</li>
</ul>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Minecraft may fail silently or display a generic error.</p>
<h3 dir="auto" node="[object Object]">Advanced and Professional Use Cases</h3>
<ul dir="auto" node="[object Object]">
<li node="[object Object]">Multi-version resource packs</li>
<li node="[object Object]">Server-side enforced language packs</li>
<li node="[object Object]">Modular branding packs</li>
<li node="[object Object]">Long-term pack maintenance</li>
<li node="[object Object]">Cross-version model compatibility</li>
<li node="[object Object]">Overlay-driven schema migrations</li>
</ul>
<h3 dir="auto" node="[object Object]">Best Practices</h3>
<ul dir="auto" node="[object Object]">
<li node="[object Object]">Treat pack.mcmeta as infrastructure</li>
<li node="[object Object]">Use overlays instead of duplicate packs</li>
<li node="[object Object]">Match pack_format exactly when possible</li>
<li node="[object Object]">Validate JSON before testing</li>
<li node="[object Object]">Document pack_format changes internally</li>
</ul>
<h3 dir="auto" node="[object Object]">Summary</h3>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">pack.mcmeta is:</p>
<ul dir="auto" node="[object Object]">
<li node="[object Object]">The validation gate</li>
<li node="[object Object]">The compatibility contract</li>
<li node="[object Object]">The version router</li>
<li node="[object Object]">The root authority</li>
</ul>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">If this file is wrong, nothing else matters.</p>
<h1 dir="auto" node="[object Object]">The pack Object</h1>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">The pack object is mandatory and defines the pack’s identity and compatibility.</p>
<h4 dir="auto" node="[object Object]">Example pack.mcmeta:</h4>
<div dir="auto"><div data-testid="code-block"><div><div><span>JSON</span></div><div><div><div style="opacity: 1;"></div></div></div><div style="border-radius: 0px 0px 12px 12px; border-top: none; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; padding: 0px 16px 16px; margin-top: 0px; font-size: 0.9em; font-family: var(--font-ibm-plex-mono); line-height: 1.5em; background-color: hsl(var(--surface-inset)); color: var(--fg-primary); display: block; overflow: auto;"><pre tabindex="0" style="background-color: rgb(34, 34, 34); color: rgb(230, 230, 230);"><code><span><span style="color: rgb(230, 230, 230);">{</span></span>
<span><span style="color: rgb(156, 220, 254);">  "pack"</span><span style="color: rgb(230, 230, 230);">: {</span></span>
<span><span style="color: rgb(156, 220, 254);">    "pack_format"</span><span style="color: rgb(230, 230, 230);">: </span><span style="color: rgb(181, 206, 168);">26</span><span style="color: rgb(230, 230, 230);">,</span></span>
<span><span style="color: rgb(156, 220, 254);">    "description"</span><span style="color: rgb(230, 230, 230);">: </span><span style="color: rgb(206, 145, 120);">"Example Pack"</span></span>
<span><span style="color: rgb(230, 230, 230);">  }</span></span>
<span><span style="color: rgb(230, 230, 230);">}</span></span></code></pre></div><div></div></div><div></div></div></div>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Required Fields:</p>
<ul dir="auto" node="[object Object]">
<li node="[object Object]">pack_format</li>
<li node="[object Object]">description</li>
</ul>
<blockquote dir="auto" node="[object Object]"><p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Note: These values are subject to change without notice. Always check the latest Minecraft version for updates.</p></blockquote>
<h2 dir="auto" node="[object Object]">pack_format — Compatibility Schema</h2>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">pack_format is an integer representing the internal asset schema version, not the game version.
It controls:</p>
<ul dir="auto" node="[object Object]">
<li node="[object Object]">Whether the pack loads</li>
<li node="[object Object]">Whether warnings are shown</li>
<li node="[object Object]">Which asset rules apply</li>
<li node="[object Object]">Whether overlays activate</li>
</ul>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Behavior Rules:</p>
<ul dir="auto" node="[object Object]">
<li node="[object Object]">Lower than expected: Pack loads with a warning</li>
<li node="[object Object]">Higher than expected: Pack is disabled</li>
<li node="[object Object]">Exact match: Pack loads normally</li>
</ul>
<h3 dir="auto" node="[object Object]">Resource Pack pack_format Reference</h3>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">This table applies to resource packs only.</p>

































































































<div><div><div></div></div><div dir="auto" style=""><div style="height: 100%; width: 1px; left: 0px; flex-shrink: 0;"></div>
Minecraft Version(s) | pack_format
-- | --
1.6.1 – 1.8.9 | 1
1.9 – 1.10.2 | 2
1.11 – 1.12.2 | 3
1.13 – 1.14.4 | 4
1.15 – 1.16.1 | 5
1.16.2 – 1.16.5 | 6
1.17 – 1.17.1 | 7
1.18 – 1.18.2 | 8
1.19 – 1.19.2 | 9
1.19.3 | 12
1.19.4 | 13
1.20 – 1.20.1 | 15
1.20.2 | 18
1.20.3 – 1.20.4 | 22
1.20.5 | 32
1.21.4 | 46
1.21.5 | 55
1.21.6 | 63
1.21.7 | 64
1.21.8 | 64
1.21.9 | 69
1.21.10 | 69

<div style="height: 100%; width: 1px; right: 0px; flex-shrink: 0;"></div></div></div>
<blockquote dir="auto" node="[object Object]"><p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Note: For snapshots between versions (e.g., 25w15a to 25w21a for 1.21.6 development), intermediate pack_formats like 56–62 may exist but are not required for stable releases.</p></blockquote>
<h2 dir="auto" node="[object Object]">description — Pack Display Metadata</h2>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">The description field controls how the pack appears in the Resource Pack menu.
Supported Formats:</p>
<ul dir="auto" node="[object Object]">
<li node="[object Object]">Plain string</li>
<li node="[object Object]">Formatting-code string</li>
<li node="[object Object]">JSON text component array</li>
</ul>
<h4 dir="auto" node="[object Object]">Plain String Example</h4>
<div dir="auto"><div data-testid="code-block"><div><div><span>JSON</span></div><div><div><div style="opacity: 1;"></div></div></div><div style="border-radius: 0px 0px 12px 12px; border-top: none; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; padding: 0px 16px 16px; margin-top: 0px; font-size: 0.9em; font-family: var(--font-ibm-plex-mono); line-height: 1.5em; background-color: hsl(var(--surface-inset)); color: var(--fg-primary); display: block; overflow: auto;"><pre tabindex="0" style="background-color: rgb(34, 34, 34); color: rgb(230, 230, 230);"><code><span><span style="color: rgb(206, 145, 120);">"description"</span><span style="color: rgb(230, 230, 230);">: </span><span style="color: rgb(206, 145, 120);">"Void Casino Resource Pack"</span></span></code></pre></div><div></div></div><div></div></div></div>
<h4 dir="auto" node="[object Object]">JSON Text Component Example</h4>
<div dir="auto"><div data-testid="code-block"><div><div><span>JSON</span></div><div><div><div style="opacity: 1;"></div></div></div><div style="border-radius: 0px 0px 12px 12px; border-top: none; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; padding: 0px 16px 16px; margin-top: 0px; font-size: 0.9em; font-family: var(--font-ibm-plex-mono); line-height: 1.5em; background-color: hsl(var(--surface-inset)); color: var(--fg-primary); display: block; overflow: auto;"><pre tabindex="0" style="background-color: rgb(34, 34, 34); color: rgb(230, 230, 230);"><code><span><span style="color: rgb(206, 145, 120);">"description"</span><span style="color: rgb(230, 230, 230);">: [</span></span>
<span><span style="color: rgb(230, 230, 230);">  { </span><span style="color: rgb(156, 220, 254);">"text"</span><span style="color: rgb(230, 230, 230);">: </span><span style="color: rgb(206, 145, 120);">"Void Casino</span><span style="color: rgb(215, 186, 125);">\n</span><span style="color: rgb(206, 145, 120);">"</span><span style="color: rgb(230, 230, 230);">, </span><span style="color: rgb(156, 220, 254);">"color"</span><span style="color: rgb(230, 230, 230);">: </span><span style="color: rgb(206, 145, 120);">"dark_purple"</span><span style="color: rgb(230, 230, 230);">, </span><span style="color: rgb(156, 220, 254);">"bold"</span><span style="color: rgb(230, 230, 230);">: </span><span style="color: rgb(86, 156, 214);">true</span><span style="color: rgb(230, 230, 230);"> },</span></span>
<span><span style="color: rgb(230, 230, 230);">  { </span><span style="color: rgb(156, 220, 254);">"text"</span><span style="color: rgb(230, 230, 230);">: </span><span style="color: rgb(206, 145, 120);">"Forged in shadow, honored in stone."</span><span style="color: rgb(230, 230, 230);">, </span><span style="color: rgb(156, 220, 254);">"italic"</span><span style="color: rgb(230, 230, 230);">: </span><span style="color: rgb(86, 156, 214);">true</span><span style="color: rgb(230, 230, 230);"> }</span></span>
<span><span style="color: rgb(230, 230, 230);">]</span></span></code></pre></div><div></div></div><div></div></div></div>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">JSON descriptions support:</p>
<ul dir="auto" node="[object Object]">
<li node="[object Object]">Colors</li>
<li node="[object Object]">Line breaks</li>
<li node="[object Object]">Bold and italic formatting</li>
<li node="[object Object]">Events such as hover and click</li>
</ul>
<h1 dir="auto" node="[object Object]">The language Object</h1>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Introduced in 1.13, the language object declares language definitions bundled with the pack.</p>
<h4 dir="auto" node="[object Object]">Example pack.mcmeta:</h4>
<div dir="auto"><div data-testid="code-block"><div><div><span>JSON</span></div><div><div><div style="opacity: 1;"></div></div></div><div style="border-radius: 0px 0px 12px 12px; border-top: none; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; padding: 0px 16px 16px; margin-top: 0px; font-size: 0.9em; font-family: var(--font-ibm-plex-mono); line-height: 1.5em; background-color: hsl(var(--surface-inset)); color: var(--fg-primary); display: block; overflow: auto;"><pre tabindex="0" style="background-color: rgb(34, 34, 34); color: rgb(230, 230, 230);"><code><span><span style="color: rgb(230, 230, 230);">{</span></span>
<span><span style="color: rgb(156, 220, 254);">  "language"</span><span style="color: rgb(230, 230, 230);">: {</span></span>
<span><span style="color: rgb(156, 220, 254);">    "en_us"</span><span style="color: rgb(230, 230, 230);">: {</span></span>
<span><span style="color: rgb(156, 220, 254);">      "name"</span><span style="color: rgb(230, 230, 230);">: </span><span style="color: rgb(206, 145, 120);">"English (Void)"</span><span style="color: rgb(230, 230, 230);">,</span></span>
<span><span style="color: rgb(156, 220, 254);">      "region"</span><span style="color: rgb(230, 230, 230);">: </span><span style="color: rgb(206, 145, 120);">"Umbra"</span><span style="color: rgb(230, 230, 230);">,</span></span>
<span><span style="color: rgb(156, 220, 254);">      "bidirectional"</span><span style="color: rgb(230, 230, 230);">: </span><span style="color: rgb(86, 156, 214);">false</span></span>
<span><span style="color: rgb(230, 230, 230);">    }</span></span>
<span><span style="color: rgb(230, 230, 230);">  }</span></span>
<span><span style="color: rgb(230, 230, 230);">}</span></span></code></pre></div><div></div></div><div></div></div></div>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Fields:</p>
<ul dir="auto" node="[object Object]">
<li node="[object Object]">name – Required. Display name in the language menu.</li>
<li node="[object Object]">region – Optional. Region descriptor.</li>
<li node="[object Object]">bidirectional – Optional. Enables right-to-left text rendering.</li>
</ul>
<h3 dir="auto" node="[object Object]">Language File Resolution</h3>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Language definitions correspond to files located at:
<span>assets/&lt;namespace&gt;/lang/&lt;language_code&gt;.json</span></p>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Example:
<span>assets/minecraft/lang/en_us.json</span></p>
<blockquote dir="auto" node="[object Object]"><p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Note: Declared languages without corresponding files are ignored.</p></blockquote>
<h1 dir="auto" node="[object Object]">The overlays Object</h1>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Introduced in Minecraft 1.20, overlays allow a single pack to support multiple pack_format values.
This system exists to prevent duplication and enable clean version separation.</p>
<h4 dir="auto" node="[object Object]">Example pack.mcmeta:</h4>
<div dir="auto"><div data-testid="code-block"><div><div><span>JSON</span></div><div><div><div style="opacity: 1;"></div></div></div><div style="border-radius: 0px 0px 12px 12px; border-top: none; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; padding: 0px 16px 16px; margin-top: 0px; font-size: 0.9em; font-family: var(--font-ibm-plex-mono); line-height: 1.5em; background-color: hsl(var(--surface-inset)); color: var(--fg-primary); display: block; overflow: auto;"><pre tabindex="0" style="background-color: rgb(34, 34, 34); color: rgb(230, 230, 230);"><code><span><span style="color: rgb(230, 230, 230);">{</span></span>
<span><span style="color: rgb(156, 220, 254);">  "overlays"</span><span style="color: rgb(230, 230, 230);">: {</span></span>
<span><span style="color: rgb(156, 220, 254);">    "entries"</span><span style="color: rgb(230, 230, 230);">: [</span></span>
<span><span style="color: rgb(230, 230, 230);">      {</span></span>
<span><span style="color: rgb(156, 220, 254);">        "formats"</span><span style="color: rgb(230, 230, 230);">: [</span><span style="color: rgb(181, 206, 168);">15</span><span style="color: rgb(230, 230, 230);">],</span></span>
<span><span style="color: rgb(156, 220, 254);">        "directory"</span><span style="color: rgb(230, 230, 230);">: </span><span style="color: rgb(206, 145, 120);">"overlays/1_20"</span></span>
<span><span style="color: rgb(230, 230, 230);">      },</span></span>
<span><span style="color: rgb(230, 230, 230);">      {</span></span>
<span><span style="color: rgb(156, 220, 254);">        "formats"</span><span style="color: rgb(230, 230, 230);">: [</span><span style="color: rgb(181, 206, 168);">18</span><span style="color: rgb(230, 230, 230);">, </span><span style="color: rgb(181, 206, 168);">22</span><span style="color: rgb(230, 230, 230);">, </span><span style="color: rgb(181, 206, 168);">26</span><span style="color: rgb(230, 230, 230);">],</span></span>
<span><span style="color: rgb(156, 220, 254);">        "directory"</span><span style="color: rgb(230, 230, 230);">: </span><span style="color: rgb(206, 145, 120);">"overlays/modern"</span></span>
<span><span style="color: rgb(230, 230, 230);">      }</span></span>
<span><span style="color: rgb(230, 230, 230);">    ]</span></span>
<span><span style="color: rgb(230, 230, 230);">  }</span></span>
<span><span style="color: rgb(230, 230, 230);">}</span></span></code></pre></div><div></div></div><div></div></div></div>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Fields:</p>
<ul dir="auto" node="[object Object]">
<li node="[object Object]">formats – List of pack_format values this overlay applies to.</li>
<li node="[object Object]">directory – Folder containing override assets.</li>
</ul>
<h3 dir="auto" node="[object Object]">Overlay Resolution Rules</h3>
<ul dir="auto" node="[object Object]">
<li node="[object Object]">The base pack always loads first</li>
<li node="[object Object]">Matching overlays load afterward</li>
<li node="[object Object]">Overlay assets override base assets</li>
<li node="[object Object]">Multiple overlays may apply if formats overlap</li>
<li node="[object Object]">Overlays do not replace pack.mcmeta</li>
</ul>
<h3 dir="auto" node="[object Object]">Overlay Directory Layout</h3>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Overlay folders mirror standard pack structure.
Example:</p>
<div dir="auto"><div data-testid="code-block"><div><div><span>text</span></div><div><div><div style="opacity: 1;"></div></div></div><div style="border-radius: 0px 0px 12px 12px; border-top: none; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; padding: 0px 16px 16px; margin-top: 0px; font-size: 0.9em; font-family: var(--font-ibm-plex-mono); line-height: 1.5em; background-color: hsl(var(--surface-inset)); color: var(--fg-primary); display: block; overflow: auto;"><pre tabindex="0" style="background-color: rgb(34, 34, 34); color: rgb(230, 230, 230);"><code><span><span>overlays/</span></span>
<span><span>  modern/</span></span>
<span><span>    assets/</span></span>
<span><span>      minecraft/</span></span></code></pre></div><div></div></div><div></div></div></div>
<blockquote dir="auto" node="[object Object]"><p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Note: Use overlays for maintaining compatibility across versions without duplicating entire packs.</p></blockquote>
<h1 dir="auto" node="[object Object]">pack.mcmeta in Data Packs</h1>
<h4 dir="auto" node="[object Object]">Example Data Pack Definition</h4>
<div dir="auto"><div data-testid="code-block"><div><div><span>JSON</span></div><div><div><div style="opacity: 1;"></div></div></div><div style="border-radius: 0px 0px 12px 12px; border-top: none; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-color: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; padding: 0px 16px 16px; margin-top: 0px; font-size: 0.9em; font-family: var(--font-ibm-plex-mono); line-height: 1.5em; background-color: hsl(var(--surface-inset)); color: var(--fg-primary); display: block; overflow: auto;"><pre tabindex="0" style="background-color: rgb(34, 34, 34); color: rgb(230, 230, 230);"><code><span><span style="color: rgb(230, 230, 230);">{</span></span>
<span><span style="color: rgb(156, 220, 254);">  "pack"</span><span style="color: rgb(230, 230, 230);">: {</span></span>
<span><span style="color: rgb(156, 220, 254);">    "pack_format"</span><span style="color: rgb(230, 230, 230);">: </span><span style="color: rgb(181, 206, 168);">26</span><span style="color: rgb(230, 230, 230);">,</span></span>
<span><span style="color: rgb(156, 220, 254);">    "description"</span><span style="color: rgb(230, 230, 230);">: </span><span style="color: rgb(206, 145, 120);">"Void Casino Datapack"</span></span>
<span><span style="color: rgb(230, 230, 230);">  }</span></span>
<span><span style="color: rgb(230, 230, 230);">}</span></span></code></pre></div><div></div></div><div></div></div></div>
<p dir="auto" node="[object Object]" style="white-space: pre-wrap;">For data pack pack_format values, refer to the official Minecraft wiki or update based on the latest version. Recent examples include:</p>
<ul dir="auto" node="[object Object]">
<li node="[object Object]">1.21.4: 61</li>
<li node="[object Object]">1.21.5: 71</li>
<li node="[object Object]">1.21.6: 80</li>
<li node="[object Object]">And higher for later updates.</li>
</ul>
<blockquote dir="auto" node="[object Object]"><p dir="auto" node="[object Object]" style="white-space: pre-wrap;">Note: Always verify data pack formats separately, as they evolve independently from resource packs and often include changes to commands, NBT, and data structures.</p></blockquote><!--EndFragment-->
</body>
</html>📘 pack.mcmeta – The Root Metadata File
pack.mcmeta is the root metadata definition file for all Minecraft resource packs and data packs.
It functions as the entry point, compatibility gate, and version router for the entire pack.
Minecraft evaluates pack.mcmeta before any assets, data, models, textures, or language files are read.
If this file is missing, invalid, or incompatible, the pack is rejected outright.

Historical Context
The pack.mcmeta file was introduced alongside the resource pack system in Minecraft 1.6 as a replacement for the older texture pack format. Its purpose was to:

Provide forward-compatibility signaling
Prevent silent corruption across versions
Enable controlled evolution of asset schemas

Over time, pack.mcmeta evolved from a simple version marker into a multi-version dispatch system supporting overlays, localization, and structured text.
Mandatory File Characteristics
The following rules are absolute:

File name must be exactly pack.mcmeta
Must exist in the root directory of the pack
Must be valid JSON
Must be encoded in UTF-8
Must contain a top-level pack object
Must define pack.pack_format

Violation of any rule causes the pack to be ignored or disabled.
Load Order and Validation
Minecraft processes packs in this order:

Detect pack directory
Parse pack.mcmeta
Validate JSON structure
Validate pack_format
Resolve overlays
Load assets and data

Failure at steps 2–4 aborts loading entirely.
Top-Level JSON Structure
Valid root-level objects include:

pack – Required. Core metadata and compatibility.
language – Optional. Declares available language files.
overlays – Optional. Enables multi-version asset routing.

No other root keys are recognized.
[The pack Object](https://github.com/Nycto9648/PacksIndex/wiki/pack.mcmeta?referrer=grok.com#the-pack-object)
[The language Object](https://github.com/Nycto9648/PacksIndex/wiki/pack.mcmeta?referrer=grok.com#the-language-object)
[The overlays Object](https://github.com/Nycto9648/PacksIndex/wiki/pack.mcmeta?referrer=grok.com#the-overlays-object)
pack.mcmeta in Data Packs
Data packs also require pack.mcmeta, but use different pack_format values.
Note: Resource pack and data pack pack_format values are not interchangeable.
Error Conditions and Failure Modes
Common reasons packs fail to load:

Invalid JSON syntax (e.g., trailing commas, smart quotes)
Incorrect encoding
Incorrect pack_format
File named incorrectly
pack.mcmeta placed in subdirectory
Unsupported root keys

Minecraft may fail silently or display a generic error.
Advanced and Professional Use Cases

Multi-version resource packs
Server-side enforced language packs
Modular branding packs
Long-term pack maintenance
Cross-version model compatibility
Overlay-driven schema migrations

Best Practices

Treat pack.mcmeta as infrastructure
Use overlays instead of duplicate packs
Match pack_format exactly when possible
Validate JSON before testing
Document pack_format changes internally

Summary
pack.mcmeta is:

The validation gate
The compatibility contract
The version router
The root authority

If this file is wrong, nothing else matters.
The pack Object
The pack object is mandatory and defines the pack’s identity and compatibility.
Example pack.mcmeta:
JSON{
  "pack": {
    "pack_format": 26,
    "description": "Example Pack"
  }
}
Required Fields:

pack_format
description

Note: These values are subject to change without notice. Always check the latest Minecraft version for updates.
pack_format — Compatibility Schema
pack_format is an integer representing the internal asset schema version, not the game version.
It controls:

Whether the pack loads
Whether warnings are shown
Which asset rules apply
Whether overlays activate

Behavior Rules:

Lower than expected: Pack loads with a warning
Higher than expected: Pack is disabled
Exact match: Pack loads normally

Resource Pack pack_format Reference
This table applies to resource packs only.

































































































Minecraft Version(s)pack_format1.6.1 – 1.8.911.9 – 1.10.221.11 – 1.12.231.13 – 1.14.441.15 – 1.16.151.16.2 – 1.16.561.17 – 1.17.171.18 – 1.18.281.19 – 1.19.291.19.3121.19.4131.20 – 1.20.1151.20.2181.20.3 – 1.20.4221.20.5321.21.4461.21.5551.21.6631.21.7641.21.8641.21.9691.21.1069
Note: For snapshots between versions (e.g., 25w15a to 25w21a for 1.21.6 development), intermediate pack_formats like 56–62 may exist but are not required for stable releases.
description — Pack Display Metadata
The description field controls how the pack appears in the Resource Pack menu.
Supported Formats:

Plain string
Formatting-code string
JSON text component array

Plain String Example
JSON"description": "Void Casino Resource Pack"
JSON Text Component Example
JSON"description": [
  { "text": "Void Casino\n", "color": "dark_purple", "bold": true },
  { "text": "Forged in shadow, honored in stone.", "italic": true }
]
JSON descriptions support:

Colors
Line breaks
Bold and italic formatting
Events such as hover and click

The language Object
Introduced in 1.13, the language object declares language definitions bundled with the pack.
Example pack.mcmeta:
JSON{
  "language": {
    "en_us": {
      "name": "English (Void)",
      "region": "Umbra",
      "bidirectional": false
    }
  }
}
Fields:

name – Required. Display name in the language menu.
region – Optional. Region descriptor.
bidirectional – Optional. Enables right-to-left text rendering.

Language File Resolution
Language definitions correspond to files located at:
assets/<namespace>/lang/<language_code>.json
Example:
assets/minecraft/lang/en_us.json
Note: Declared languages without corresponding files are ignored.
The overlays Object
Introduced in Minecraft 1.20, overlays allow a single pack to support multiple pack_format values.
This system exists to prevent duplication and enable clean version separation.
Example pack.mcmeta:
JSON{
  "overlays": {
    "entries": [
      {
        "formats": [15],
        "directory": "overlays/1_20"
      },
      {
        "formats": [18, 22, 26],
        "directory": "overlays/modern"
      }
    ]
  }
}
Fields:

formats – List of pack_format values this overlay applies to.
directory – Folder containing override assets.

Overlay Resolution Rules

The base pack always loads first
Matching overlays load afterward
Overlay assets override base assets
Multiple overlays may apply if formats overlap
Overlays do not replace pack.mcmeta

Overlay Directory Layout
Overlay folders mirror standard pack structure.
Example:
textoverlays/
  modern/
    assets/
      minecraft/
Note: Use overlays for maintaining compatibility across versions without duplicating entire packs.
pack.mcmeta in Data Packs
Example Data Pack Definition
JSON{
  "pack": {
    "pack_format": 26,
    "description": "Void Casino Datapack"
  }
}
For data pack pack_format values, refer to the official Minecraft wiki or update based on the latest version. Recent examples include:

1.21.4: 61
1.21.5: 71
1.21.6: 80
And higher for later updates.

Note: Always verify data pack formats separately, as they evolve independently from resource packs and often include changes to commands, NBT, and data structures.
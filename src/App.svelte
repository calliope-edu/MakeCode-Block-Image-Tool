<main class="container">
    <hgroup>
        <h1>MakeCode Block Bilder für Calliope mini</h1>
        <h2>Mit diesem Tool können die Blöcke aus MakeCode anhand von Code als Bilder in SVG und als PNG erstellt werden.</h2>
    </hgroup>

    <form>

        <label for="projectUrl">
            MakeCode Projekt Link (Optional)
            <input type="text" id="projectUrl" name="projectUrl" placeholder="https://makecode.calliope.cc/..." bind:value={packageIdStrURL} />
            <small>MakeCode Projekt-URL über die Teilen Funktion erstellen und hier eingeben, um dort geladene Erweiterungen verwenden zu können oder das ganze Projekt zu rendern.</small>
        </label>

        <div class="grid">

            <label for="snippet">
                Snippet Modus<br>
                <input type="checkbox" id="snippet" name="snippet" bind:checked="{snippetModeBool}" role="switch" style="display:block; margin:32px 0px;" />
                <small>Umschließenden Start-Block entfernen</small>
            </label>

            <label for="printMode">
                Druck-Modus<br>
                <input type="checkbox" id="printMode" name="printMode" bind:checked="{printModeBool}" role="switch" style="display:block; margin:32px 0px;" />
                <small>Schwarz/Weiß mit dicken Umrandungen, wie beim Drucken aus MakeCode</small>
            </label>

            <label for="unusedBlocks">
                Lose Blöcke farbig<br>
                <input type="checkbox" id="unusedBlocks" name="unusedBlocks" bind:checked="{unusedBlocksBool}" role="switch" style="display:block; margin:32px 0px;" />
                <small>Nicht angeschlossene Blöcke farbig statt grau darstellen, z. B. für Parsons-Puzzles. Gilt für ganze Projekte (Projekt Link, Code-Feld leer) und Blocks-XML im Code-Feld.</small>
            </label>

            <label for="scalePng">
                PNG Skalieren
                <input type="number" name="scalePng" min=0 bind:value={scalePng} />
                <small>Mit einem größeren Wert erhält man ein großeres PNG Bild.</small>
            </label>

        </div>

        <div class="grid">
            <label for="extensions">
                Erweiterungen (Optional)
                <input type="text" id="extensions" name="extensions" placeholder="https://github.com/microsoft/pxt-neopixel, servo" bind:value={extensionsStr} />
                <small>GitHub-Links oder Namen von Erweiterungen, durch Komma getrennt. Wird ignoriert, wenn oben ein Projekt Link angegeben ist (dann gelten dessen Erweiterungen).</small>
            </label>

            <label for="language">
                Sprache der Blöcke
                <select id="language" name="language" bind:value={language}>
                    {#each LANGUAGES as lang}
                        <option value={lang}>{languageName(lang)} ({lang})</option>
                    {/each}
                </select>
            </label>
        </div>

        <label for="code">
            Code
            <textarea name="code" bind:value={code} placeholder="basic.showIcon(IconNames.Heart) ..."></textarea>
            <small>Leer lassen und oben einen MakeCode Projekt Link angeben, um ein ganzes Projekt zu rendern.</small>
        </label>
  
    </form>


    <div class="grid">
        <a download="bild.svg" bind:this={svgLink}><button>SVG herunterladen</button></a> 
        <a download="bild.png" bind:this={pngLink}><button>PNG herunterladen</button></a>
    </div>

    <div class="item codeImage">
        <div class="grid">
            <div class="image-container" bind:this={svgContainer}></div>
            <div class="image-containerPNG" bind:this={pngContainer}></div>
        </div>
	</div>

    <hr style="margin: 50px 0px;">
    <a href="https://github.com/calliope-edu/MakeCode-Block-Image-Tool" target="_blank">
        <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub-Logo" />
    </a>

    <a href="https://github.com/calliope-edu/MakeCode-Block-Image-Tool" target="_blank">
        <img src="https://badgen.net/github/last-commit/calliope-edu/MakeCode-Block-Image-Tool" alt="GitHub last commit" />
    </a>  

    <a href="https://github.com/calliope-edu/MakeCode-Block-Image-Tool/blob/master/LICENSE" target="_blank">
        <img src="https://img.shields.io/github/license/calliope-edu/MakeCode-Block-Image-Tool.svg" alt="MIT License" />
    </a>

    <a href="https://github.com/calliope-edu/MakeCode-Block-Image-Tool/issues" target="_blank">
        <img src="https://img.shields.io/github/issues/calliope-edu/MakeCode-Block-Image-Tool.svg" alt="GitHub open issues" />
    </a>

</main>

<pre class="makecodeSnippet lds-dual-ring" id="snippet_1" bind:this={codePre}>
    {code}
</pre>

<iframe bind:this={iframeHandler} src={iframeSrc} style="position: absolute; left: 0; bottom: 0; width: 1px; height: 1px; border: none;"></iframe>

<ThemeToggle />

<style>

	textarea {
		width: 100%;
		height: 12em;
        font-family: monospace;
	}

	.makecodeSnippet {
		display: none;
	}

    ::placeholder {
        opacity: .3;
    }

</style>

<script>
    import { tick } from 'svelte';
    import ThemeToggle from './ThemeToggle.svelte';
        
    let code = ``; // code to be rendered as png
    $: codeToRender = (code.length < 2) ? "" : code; // if code is empty, set to empty string
    let packageIdStrURL = ''; // MakeCode Project url
    $: packageIdStr = packageIdStrURL.substring(packageIdStrURL.lastIndexOf("/") + 1); // get project id from url
    let extensionsStr = ''; // extensions to load, e.g. "https://github.com/microsoft/pxt-neopixel, servo"
    $: packageStr = extensionsToPackageStr(extensionsStr);
    let snippetModeBool = true; // if true, remove surrounding start block
    let unusedBlocksBool = false; // if true, render unattached (disabled) blocks in color
    let printModeBool = false; // if true, render black/white like MakeCode's print view
    let scalePng = 1; // faktor to scale png image
    let svgCode; 
    
    let codePre;
    let iframeHandler;
    let svgContainer;
    let pngContainer; // container for png image
    let pngLink; // download link to png image
    let svgLink; // download link to svg image

    const editorURL = "https://makecode.calliope.cc/";

    // Languages offered by MakeCode for Calliope mini (appTheme.availableLocales)
    const LANGUAGES = ["de", "en", "ar", "bg", "ca", "cs", "cy", "da", "el", "es-ES", "fi", "fr", "gn", "he", "hu", "is", "it", "ja", "ko", "lo", "nl", "nb", "nn-NO", "pl", "pt-BR", "pt-PT", "ru", "si-LK", "sk", "sr", "sv-SE", "tr", "uk", "vi", "zh-CN", "zh-TW"];
    let language = "de";
    $: iframeSrc = `${editorURL}--docs?render=1&lang=${encodeURIComponent(language)}`;

    function languageName(code) {
        try {
            const name = new Intl.DisplayNames([code], { type: "language" }).of(code);
            return name.charAt(0).toLocaleUpperCase(code) + name.slice(1);
        } catch (e) {
            return code;
        }
    }

    $: renderSnippets(codeToRender, packageIdStr, packageStr, snippetModeBool, unusedBlocksBool, printModeBool, scalePng, code)
    
    //// MakeCode Renderer
        var makeCodeRenderPre = makeCodeRenderPre || (function () {
    
        let renderJob = 0;
        async function renderPre() {
            const job = ++renderJob;
            const renderCode = await getRenderCode();
            if (job !== renderJob) return; // a newer render was started meanwhile
            iframeHandler.contentWindow.postMessage({
                type: "renderblocks",
                id: codePre.id,
                code: renderCode,
                options: {
                    packageId: packageIdStr,
                    package: packageStr,
                    snippetMode: snippetModeBool
                }
            }, editorURL);
        }
    
        // listen for messages
        window.addEventListener("message", function (ev) {
            var msg = ev.data;
            if (msg.source != "makecode") return;
    
            // console.log(msg.type)
            switch (msg.type) {
                case "renderready":
                    renderPre();
                    break;
                case "renderblocks":
                    var svg = msg.svg; // this is an string containing SVG
                    if (!svg) { console.warn("MakeCode render failed", msg.error); break; }
                    var id = msg.id; // this is the id you sent
                    svgCode = svg.replace(/,\.blocklyDropDownContent \.blocklyPianoDiv.*\]\]><\/style>/gims, "]]></style>");
                    if (printModeBool) svgCode = applyPrintStyle(svgCode);
                    var svgUri = "data:image/svg+xml;charset=utf-8," + encodeURIComponent(svgCode);
                    // replace text with svg
                    var img = document.createElement("img");
                    svgLink.href=svgUri;
                    img.src = svgUri;
                    img.width = msg.width;
                    img.height = msg.height;
                    var code = document.getElementById(id);
                    svgContainer.innerHTML = '';
                    pngContainer.innerHTML = '';
                    svgContainer.appendChild(img);
                    
                    svgToPng(svgCode,(imgData)=>{
                        const pngImage = document.createElement('img');
                        pngContainer.innerHTML = '';
                        pngContainer.appendChild(pngImage);
                        pngImage.src=imgData;
                        pngLink.href = imgData;
                        
                    });
                    break;
            }
        }, false);
    
        return renderPre;
        })();
    
        async function renderSnippets() {
            await tick();
            makeCodeRenderPre(codePre);
        }
    //// END MakeCode Renderer


    /// Unused (loose) blocks
    // Loose blocks only exist in the blocks file (main.blocks), not in the JavaScript code.
    // MakeCode stores them as disabled, which renders them grey; removing that flag renders them in color.
        const projectBlocksCache = {};

        async function getRenderCode() {
            let renderCode = codeToRender;
            // whole project: render its blocks file, so loose blocks are included
            if (!renderCode && packageIdStr) renderCode = await fetchProjectBlocks(packageIdStr);
            if (unusedBlocksBool && /^\s*<xml/.test(renderCode)) renderCode = enableAllBlocks(renderCode);
            return renderCode;
        }

        async function fetchProjectBlocks(id) {
            if (!(id in projectBlocksCache)) {
                try {
                    const res = await fetch(`${editorURL}api/${encodeURIComponent(id)}/text`);
                    projectBlocksCache[id] = res.ok ? (await res.json())["main.blocks"] || "" : "";
                } catch (e) {
                    console.warn("Could not load project blocks", e);
                    return "";
                }
            }
            return projectBlocksCache[id];
        }

        function enableAllBlocks(xml) {
            const doc = new DOMParser().parseFromString(xml, "text/xml");
            if (doc.getElementsByTagName("parsererror").length) return xml;
            for (const el of doc.getElementsByTagName("*")) {
                el.removeAttribute("disabled");
                el.removeAttribute("disabled-reasons");
            }
            return new XMLSerializer().serializeToString(doc);
        }
    /// END Unused (loose) blocks


    /// Extensions
    // MakeCode's renderer accepts a comma separated list of dependencies ("name" or "name=github:owner/repo").
        function extensionsToPackageStr(str) {
            return str.split(/[,\n]/).map(toPackageSpec).filter(Boolean).join(",");
        }

        function toPackageSpec(entry) {
            entry = entry.trim();
            if (!entry) return "";
            if (/^[\w-]+=/.test(entry)) return entry; // already "name=source"
            const gh = /^(?:https?:\/\/)?(?:www\.)?github\.com\/([\w.-]+)\/([\w.-]+?)(?:\.git)?(?:[\/?#].*)?$/i.exec(entry)
                || /^(?:github:)?([\w.-]+)\/([\w.-]+?)(#[\w.-]+)?$/i.exec(entry);
            if (gh) {
                const [, owner, repo, tag = ""] = gh;
                const name = repo.replace(/^pxt-/i, "").replace(/[^\w-]/g, "-");
                return `${name}=github:${owner}/${repo}${tag.startsWith("#") ? tag : ""}`;
            }
            return /^[\w-]+$/.test(entry) ? entry : ""; // built-in extension, e.g. "servo"
        }
    /// END Extensions


    /// Print mode
    // Same rules MakeCode applies to blocks when printing (pxt: theme/common.less, @media only print)
        // Selectors are scoped like MakeCode does it, so they win over the renderer's own (also !important) colors.
        const PRINT_RULES = [
            [".blocklyPath", "stroke-width: 3px !important; stroke: black !important; fill: white !important;"],
            [".blocklyBlockBackground, .blocklyLedOff", "stroke-width: 2px !important; stroke: black !important; fill: white !important;"],
            [".blocklyText, .blocklyDropdownText", "fill: black !important;"],
            [".blocklyLedOn", "stroke-width: 2px !important; stroke: black !important; fill: black !important;"],
            [".blocklyOutlinePath, .blocklyFieldRect.blocklyDropdownRect", "stroke-width: 2px !important; stroke: black !important; fill: transparent !important;"],
            [".blocklyCommentRect, .blocklyUneditableComment", "fill: white !important; stroke: black !important; stroke-width: 1px;"],
            [".blocklyUneditableMinimalBody", "fill: white !important;"],
            [".blocklyCommentTarget, .blocklyCommentHandleTarget, .blocklyResizeSE", "display: none !important;"],
            [".blocklyToggleRect", "fill: white !important;"],
            [".blocklyText.blocklyToggleText", "fill: black !important;"],
        ];
        const PRINT_STYLE = PRINT_RULES.map(([selectors, decl]) =>
            selectors.split(",").map(sel => sel.trim())
                .flatMap(sel => [`.pxt-renderer.classic-theme ${sel}`, `svg ${sel}`])
                .join(", ") + ` { ${decl} }`
        ).join("\n");

        function applyPrintStyle(svg) {
            const style = `<style type="text/css"><![CDATA[${PRINT_STYLE}]]></style>`;
            const end = svg.lastIndexOf("</svg>");
            return end < 0 ? svg : svg.slice(0, end) + style + svg.slice(end);
        }
    /// END Print mode
    
    
    /// SVG to PNG
        function svgToPng(svg, callback) {
            const url = getSvgUrl(svg);
            svgUrlToPng(url, (imgData) => {
                callback(imgData);
                URL.revokeObjectURL(url);
            });
        }
        function getSvgUrl(svg) {
            return  URL.createObjectURL(new Blob([svg], { type: 'image/svg+xml' }));
        }
        function svgUrlToPng(svgUrl, callback) {
            const svgImage = document.createElement('img');
            // imgPreview.style.position = 'absolute';
            // imgPreview.style.top = '-9999px';
            // pngContainer.innerHTML = '';
            pngContainer.appendChild(svgImage);
            svgImage.onload = function () {
                const canvas = document.createElement('canvas');
                canvas.width = svgImage.clientWidth * scalePng;
                canvas.height = svgImage.clientHeight * scalePng;
                const canvasCtx = canvas.getContext('2d');
                canvasCtx.drawImage(svgImage, 0, 0, canvas.width, canvas.height);
                const imgData = canvas.toDataURL('image/png');
                callback(imgData);
                // pngContainer.removeChild(imgPreview);
            };
            svgImage.src = svgUrl;
        }
    /// END SVG to PNG

</script>

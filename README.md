# BeSPoke - Markdown to Brightspace

Loy Gross

## Purpose

Originally titled MD2BSP, BeSPoke turns a Word doc or web page into plain markdown text, which then gets converted into a Brightspace web page that follows a standard Brightspace template (GCC is the default).

Faculty paste their content into a web page. The tool splits it into boxes (one per heading, paragraph, list, table, or video), shows each box the way it will look on the finished page, and lets the instructor fix labels, typos, and links without descriptive text. Tables and videos include appropriate reminders regarding titles, length, heading, caption, and direct linking to match WCAG standards. Faculty can also dress each box up as a callout, an accordion, or a tab. 

A final screen collects the best-practice extras that belong at the top and bottom of every page, such as activity length, needed materials, or references to specific learning outcomes. Then the instructor downloads a finished page, ready to upload directly to Brightspace.

The goal is consistent, standardized pages free of clutter, easily dressed up as key points or logical organizations, instead of one-off copy-and-pasted conversions. Students get pages built the same way every time, and instructors and instructional designers get a quick path to making them. Other campuses can adapt the tool to their own template (see TEMPLATE_VARIABLES.md).

### Words this project uses

- Chunk: a piece of the raw text (a heading, a paragraph, a list).
- Box: a chunk after the program has decided what it is and labeled it. This is what you see and fix on the Organize screen.
- Dressing: something a box wears: a callout, tab title, tab content, or an accordion title or accordion content. The box underneath stays what it was (a list stays a list, etc); the dressing only changes how it is shown.
- Needed Repairs: the list of things the tool thinks you should fix before you download.

### Behind the scenes

The tool has four screens, numbered 1 to 4 in the bar across the top. Under them, the engine works in three stages:

- Chunking (steps 1 and 2): when you click "Chunk it," the engine pulls the pasted text apart into chunks and puts each one in a labeled box: heading, paragraph, list, table, or video. On the Organize screen you can relabel boxes, fix typos and links, dress a box up as a callout, accordion, or tab, set a table's caption, and turn a video link into a video box.
- Building the HTML (steps 3 and 4): the Finishing Touches screen collects reading, video, and activity minutes, materials needed, key terms, guiding questions, and Week/Unit/Module. The Preview screen then shows your boxes and those details converted to HTML.
- Filling the template (Download): the HTML is dropped into the campus template file and saved as the page you upload to Brightspace.

## How to use it

### Live version (nothing to install): https://effierover.github.io/md2bsp/

1. Paste: paste your content into the box and click "Chunk it." You can copy straight from Word, Google Docs, or a web page; headings, paragraphs, lists, bold, italic, and links come across, and everything else is dropped. Imports are converted to markdown first (if not already markdown). A video link on a line by itself becomes a Video box.
2. Organize: check the boxes and the preview. Use the dropdowns to relabel a box, add a callout, or mark accordion titles and accordion content. The pencil icon allows editing; the trash can deletes a box, and an undo link appears in the gap where it was. For a video, fill in the title and length (the title is looked up for you when the browser allows it). Clear the "Needed Repairs" list. Click "Next: Finishing Touches."
3. Finishing Touches: fill in only what applies (reading, video, and activity minutes; before you start; materials needed; key terms; guiding questions; working toward; Week, Unit, or Module and its number). The video minutes are added up from your video lengths; change them if they are wrong. Click "Next: Preview."
4. Preview: look over the simulated page. Accordions show open. Pick a banner from the Banner menu in the right-hand column. Click "Download," then upload the file to Brightspace. The file name starts with W, U, or M and the number if you chose a Week, Unit, or Module (W11-title-of-page.html).

### What "Needed Repairs" checks

- Links: text that is empty, only the site name or web address, a vague phrase ("click here," "here," "read more"), or only a number like [1]. A bare web address becomes a site-name placeholder, and the tool flags it until a human writes better words.
- Headings: no Heading 1, more than one Heading 1, and skipped levels (a Heading 2 followed by a Heading 4).
- Bold lines that look like headings: a paragraph that is nothing but one bold phrase is flagged as a potential heading.
- Accordions: every title needs content, and every content box needs a title.
- Tabs: every title needs content, and every content box needs a title.
- Tables: the first row is automatically marked as a table header, and every table needs a caption.
- Videos: every video needs a title and a length typed like 3:29. A direct link is provided.

## Campus Templates, AI, and Privacy

In order to use a campus template, a default blank template file must be hosted in this repo with the campus' permission. Brightspace page templates include stylistic elements such as margins, colors, fonts, page structure, and any other content that your campus has shared such as logos, standard links, or scripts. The template holds no instructor, student, or course data.

If your page includes a YouTube or Vimeo link, the tool sends the video's URL or permanent address to the matching service for the purpose of fetching video titles only. No API keys, accounts, logins, or saved data are involved, and titles are optional: you can type them in yourself.

No AI is used when the tool runs; it is all old-fashioned Python code and libraries. BeSPoke does not call an AI service and your pasted content is never used to prompt or train anything.

Nothing built with this tool is sent to, stored in, or hosted by this repo: the tool runs in your local browser, and the finished page downloads to your own computer. The page does load its own code libraries, fonts, and banner images from public servers; your pasted content is not part of those requests.

## Files

- index.html: the web page (the four screens)
- style.css: how the page looks; uses Lato
- main.py: the web page's behavior (buttons, boxes, screens, download)
- md2bsp_web.py: the engine: cleaning, chunking, boxes, HTML, issues, page
- pyscript.toml: tells PyScript where to find md2bsp_web.py and the template
- template_gcc.html: the GCC page template the finished page is built in
- TEMPLATE_VARIABLES.md: what a template must contain, for campuses that want to use their own
- preview_banner.jpg: a stand-in banner image used only if the real banners can't be loaded
- fonts/: Lato web fonts and its license (SIL Open Font License)
- gcc_banners/: temporary repository of GCC images
- .nojekyll: tells GitHub Pages to publish the files as they are
- LICENSE: MIT license, with a note about the GCC template and branding
- README.md: this file, and the one place the project is documented

## Known issues

- Blockquotes / code and images are not built yet. Images may never be built, as they require separate uploads into Brightspace anyway.
- Pasting from Word, Google Docs, or a web page keeps only headings, paragraphs, lists, tables, bold, italic, and http/https links. Colors, fonts, and sizes are dropped. Images are left out (the tool says so). Copying from a code editor is left as plain text.
- Clicking Back to step 1 and chunking again may rebuild the boxes from the original pasted text, so relabels and edits made on the Organize screen are lost. (Going back from Preview or Finishing Touches keeps them.)
- Numbered lists must start with "1. " and bulleted lists with "- " or "* ". Nested lists are not supported (indentation is flattened).
- Links inside headings are not turned into links or checked.
- Only http:// and https:// links are recognized, and a web address that ends with ")" can be cut short.
- Underscores for italics are not supported (asterisks only).
- Headings deeper than H4 (##### and ######) become H4.
- If an accordion is set up wrongly, the whole accordion collapses to plain boxes until the repairs are made. The preview shows accordions open and cannot show how they open and close.
- A video's title is looked up from YouTube or Vimeo when the browser allows it; otherwise type it. Lengths are always typed. Panopto links are recognized only on panopto.com addresses and have no title lookup.
- The preview is a close simulation, not a copy of Brightspace.
- Features above have been checked in a live Brightspace course. Vimeo and Panopto videos have not been checked everywhere. GCC banners are hosted on GitHub for now, with plans to convert to a SUNY repository.
- The "Last published" date comes from the browser's clock.
- The web page needs an internet connection (PyScript, Font Awesome, markdown-it-py, and the video title lookup load from the web).
- The command-line run only reads and writes fixed file names (template_gcc.html, input.md, output.html).

### Planned

- Blockquotes / code.
- Recognizing a Word document whose headings are numbered ("1. Some topic," "2. Another topic") and suggesting an accordion.
- More Needed Repairs checks: missing closings, a heading with nothing under it, an accordion lead-in, the same link text pointing to different addresses, typed bullets that should be real lists, large blocks of text, and email addresses typed as plain text.
- A suggestion engine that suggests callouts, accordions, and tabs.
- Checking into other / non-standard Brightspace dressings.
- Updating the tool to match New Content Experience

## Libraries and other materials

- Python standard library: asyncio, datetime, html (including html.parser), math, os, re, sys, urllib (including urllib.parse)
- markdown-it-py (MIT license), a Python port of the JavaScript markdown-it, reads the markdown; it is installed from PyPI by micropip each time the page starts
- mdurl (MIT license), installed automatically along with markdown-it-py
- PyScript, release 2025.10.3, loaded from pyscript.net, runs the Python in the browser (through Pyodide); its micropip tool installs markdown-it-py, and its pyfetch function looks up video titles
- Font Awesome 5.9.0 (free), loaded from cdnjs, for the link, callout, video, and page-detail icons in the tool
- Lato font (SIL Open Font License), served from the fonts/ folder
- Banner images are temporarily hosted by GitHub
- The finished page also needs Bootstrap 4.3.1 (CSS and JavaScript), jQuery 3.3.1 (slim), Popper, and Font Awesome 5.9, which the GCC template loads from shared Brightspace files (see TEMPLATE_VARIABLES.md for the full list)

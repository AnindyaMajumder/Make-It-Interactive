# Reading the input

Work down each ladder and stop at the first rung that gives good text. Every ladder
ends in *ask the user*.

## Two rules that matter more than the table

**Say what you did and what you got.** One line, every time:
*"Extracted 18 pages with `pdftotext -layout`, about 12,400 words."*
Silence after a partial extraction is how a confidently wrong deck gets built.

**When a tool is missing, give both the install command and the paste alternative.**
Never say only "I couldn't read that", and never quietly build a thinner deck because
extraction half-worked.

## The ladders

### PDF

1. Your own file-reading ability, if you have one that handles PDFs.
2. `pdftotext -layout -enc UTF-8 file.pdf -` (`-layout` preserves columns and tables;
   without it, two-column papers come out interleaved and useless).
3. `python3 -c "import pypdf"` - use it only if it imports already.
4. Ask: *"Install poppler (`sudo apt install poppler-utils` / `brew install poppler`),
   or run `pdftotext -layout file.pdf out.txt` and paste `out.txt`."*

**Check the yield.** Under ~200 characters per page means it is a scan, not text:

1. `pdftoppm -r 110 -png -f 1 -l 12 file.pdf page` then read the PNGs visually.
2. `tesseract page-1.png -` if it is installed.
3. Ask for the text, or for the topic plus an outline.

**Figures.** `pdfimages -list file.pdf` inventories them; `pdfimages -png -f 4 -l 4
file.pdf fig` pulls the ones the deck needs. Do not extract all of them by reflex.

### PowerPoint (.pptx)

1. Slide text, in order:
   ```sh
   for f in $(unzip -Z1 deck.pptx 'ppt/slides/slide*.xml' | sort -V); do
     echo "--- $f"; unzip -p deck.pptx "$f" | sed -e 's#</a:p>#\n#g' -e 's/<[^>]*>//g'
   done
   ```
2. **Then the speaker notes** - `ppt/notesSlides/notesSlide*.xml`, same treatment.
   These are the best narration source you will ever get: they are what the teacher
   actually says out loud. Always check for them.
3. `soffice --headless -env:UserInstallation=file:///tmp/lo_mii --convert-to pdf
   deck.pptx` then the PDF ladder. Use this rather than `--convert-to txt`, which
   loses slide boundaries.
4. Images: `unzip -o deck.pptx 'ppt/media/*' -d media/`.

### Word (.docx)

1. `unzip -p doc.docx word/document.xml | sed -e 's#</w:p>#\n#g' -e 's/<[^>]*>//g'`
   then unescape `&amp; &lt; &gt; &quot;`.
2. `python3` with `zipfile` + `html.unescape` for safer entity handling.
3. `soffice --headless -env:UserInstallation=file:///tmp/lo_mii --convert-to txt:Text
   --outdir out doc.docx`
4. Ask them to save as plain text.

Images: `unzip -o doc.docx 'word/media/*' -d media/`.

### Spreadsheet (.xlsx)

1. `python3` with `openpyxl` if it imports.
2. `soffice --headless -env:UserInstallation=file:///tmp/lo_mii --convert-to csv
   --outdir out book.xlsx` - **first sheet only. Say so, and ask about the others.**
3. `zipfile` on `xl/worksheets/sheet*.xml` plus `xl/sharedStrings.xml`.
4. Ask them to save each sheet as CSV.

### CSV

Read it with python's `csv` module. Report the header, the row count, and **the
aggregates the deck actually needs** - not the raw rows. A deck shows a shape, a
comparison or a trend; it never shows 4,000 rows.

### A web link

1. Your own fetch tool, if you have one.
2. `curl -sL --max-time 25 -A "Mozilla/5.0 (make-it-interactive)" URL` then strip
   `<script>`, `<style>`, `<nav>`, `<footer>`, then remaining tags, then unescape.
3. `wget -qO- URL`.
4. On a 403, a paywall, a JavaScript-only page or a sandbox with no network: *"I can't
   reach that. Paste the text, or save the page (Ctrl+S) and point me at the file."*

A video link: ask for the transcript. Do not guess at the contents.

### Images and screenshots

1. Read it visually if you can.
2. `tesseract img.png -` for text in a scan.
3. **If you cannot see the image, say so and ask what it shows.** Never infer a
   diagram's content from its filename - a slide built on a guessed diagram is worse
   than a slide without one.

### Plain text or markdown

Read it. Over ~100 KB, split at headings and summarise per section.

### A code repository

`git ls-files` (or `find` excluding `node_modules .git dist build vendor *.lock`), then
the README, then the entry points, then whatever the user named. Cap at roughly 20
files or 100 KB. If it is larger, ask which module or function the session is about
rather than reading everything.

### Just a topic, no file

Ask three extra questions in the interview:

- Which textbook chapter, syllabus line or standard should this match?
  *Default: none, I'll use the mainstream treatment.*
- Is there a worked example you always use?
  *Default: I'll invent one and mark it for your review.*
- Anything to deliberately leave out because it is covered elsewhere?
  *Default: nothing.*

Then mark every non-obvious factual claim `verify:` in the outline. The teacher's name
goes on this deck; they need to know which lines came from you rather than from a source.

## Housekeeping

- Extracted text over 40 KB goes to `./.make-it-interactive/extract/<name>.txt` rather
  than into the conversation. Mention the folder when you deliver so the user can
  delete it.
- Always pass `-env:UserInstallation=file:///tmp/lo_mii` to `soffice`, or it fails
  whenever the user has LibreOffice open.
- Multiple inputs: extract each separately, report each, then merge in the outline -
  not before.

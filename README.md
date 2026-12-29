# RJFile

One Windows program that opens most of the files in a building project: drawings, PDFs, models, images, Word documents, spreadsheets, e-mail and project plans.
It is a single file with no installation. The program is in Norwegian and English. Made by [Rune Johansen](https://r-j.no/).

*På norsk: [LES MEG.md](LES%20MEG.md).*

**Download:** [RJFile.exe](https://github.com/runej42-stack/rjfile/releases/latest/download/RJFile.exe) (latest release)
**Website:** [r-j.no/om-rjfile.php](https://r-j.no/om-rjfile.php?sprak=en)

RJFile was called **CadViser** up to version 72. Version 73 is the first one named RJFile.

![Editing a PDF: text, shapes and layers](bilder/pdf-redigering.png)

## What it opens

* **Drawings:** DWG, DXF and PDF, and AutoCAD backup files (BAK, SV$)
* **Models:** IFC, IFCZIP and SMC (Solibri)
* **CAD:** STEP and SAT
* **Images:** JPG, PNG, BMP, GIF, TIFF, WebP and HEIC (HEIC needs the image extensions from Microsoft)
* **3D files:** OBJ, STL, PLY, OFF, 3MF, glTF/GLB, DAE and FBX
* **Documents:** Word (DOCX), RTF and ODT
* **Spreadsheets:** Excel (XLSX, XLSM, XLS), ODS, CSV and TSV
* **Text and code:** TXT, LOG, MD, HTML and source code (RS, PY, JSON ...)
* **Project plans:** MPP from Microsoft Project
* **E-mail:** MSG and EML
* **Other:** SVG, SVGZ, DWF and DWFx, help files (CHM), and ZIP files containing any of the above

Drawings, PDFs and models are never changed. An edited PDF is saved as a new file.

## What you can do

* **Find your way around:** full screen for every file type, the tools in the right-click menu, tabs for several files, two files side by side, a start page with your recent files as pictures,
  and "Find function ..", which finds any function in the program.
* **Drawings (DWG and DXF):** layers, sheets, measuring to scale, comparing revisions and printing to scale.
* **PDF:** search the whole document, bookmarks, links, comments with replies and status, fill in forms that calculate, edit (change text,
  remove an area, add text and images, rearrange pages), text recognition (OCR) and two pages side by side.
* **Measure and mark up:** length, area and angle in mm, m, km, inches or feet, scale calibration, clouds, arrows, text boxes, highlighting, stamps and counting with counters.
* **Models (IFC, SMC, STEP and 3D files):** several files in the same model, 3D files with textures, colours and gloss, sections, walk-through, properties, model check, clash detection, quantities and issues (BCF).
* **Word (DOCX, RTF and ODT):** write and save documents that Word opens correctly, with styles, tables, images, headers and footers,
  page numbers, table of contents, comments, tracked changes, footnotes, spell checking, find and replace, printing, export to PDF
  and recovery after a crash.
* **Spreadsheets and text:** Excel, ODS and CSV with sorting and filters, plain text and code with colours, Markdown, HTML and log files.
* **Other:** Outlook e-mail with attachments, Microsoft Project plans with Gantt charts, filters and grouping, ZIP files, help files (CHM), SVG and DWF.
* **Everything:** Norwegian and English, dark and light look, small and large screens, printing and "Save as PDF".

![A 3D model in full screen with the right-click menu](bilder/fullskjerm-3d.png)

![Word document with a table](bilder/word.png)

![PDF with markup and two pages side by side](bilder/pdf-markering.png)

![Spreadsheet with a quantity list](bilder/tabell.png)

![Source code with colours](bilder/kode.png)

![Help file (CHM) with a table of contents](bilder/hjelpefil.png)

The screenshots show made-up test files.

## Download and start

RJFile needs Windows 10 or 11 (64-bit). There is nothing to install.

1. Go to [Releases](https://github.com/runej42-stack/rjfile/releases/latest) and download **RJFile.exe**.
2. Put the file wherever you like and double-click it. You can also use *Open with* on a file, or press Ctrl+O inside the program.

### Windows warning the first time

The program is not digitally signed, so Windows (SmartScreen) may show a blue window saying "Windows protected your PC".
Click **More info**, then **Run anyway**. Windows then remembers your choice for that file.

## About the code

Numbers for version 78:

| | |
|---|---|
| Language | Rust |
| Own code | about 395,000 lines in 620 files (337,000 without blank lines and comments) |
| Of this, tests | at least 100,000 lines |
| Automatic tests | 1822, and 91 tests of the window itself. All passed before the release |
| Built-in help | 161 articles, in Norwegian and English |
| Open source libraries | 233, not counted in the lines above |

The idea and the choices are Rune Johansen's, and the program is made to his vision, together with an AI.

The source code of RJFile is not published. The libraries and their licences are listed in
[THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt). RJFile uses a changed copy of the DWG library acadrust (MPL-2.0).
The source code of that copy is in **acadrust-rjfile-78.zip** on the [release page](https://github.com/runej42-stack/rjfile/releases/latest).

## Your settings

Settings, markings, recent files and the word list are stored in `%APPDATA%\RJFile`.
The first time version 73 starts, it copies the data folder from CadViser. The old folder is not changed, so CadViser 71 and 72 keep working.

## License

© Rune Johansen. All rights reserved. The open source libraries belong to their authors and keep their own licences.

More about the program and the author: [r-j.no](https://r-j.no/).

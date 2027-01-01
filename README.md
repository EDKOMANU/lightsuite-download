# EdSuite

**An office suite for data scientists and researchers.** On Windows, **EdSuite** is one app for documents, spreadsheets and presentations. Each of its parts is also a small app of its own, for Windows and Android: **LightWord**, **LightSheet** and **LightSlides**. They work with Word, Excel and PowerPoint files, and add what a survey report needs: weighted tables, analyses in R without writing code, and charts and tables that stay linked from the data to the report to the slides.

Free, for Windows and Android. No account, no adverts, and your files stay on your device.

### [⬇ Download the newest version](https://github.com/EDKOMANU/EdSuite-download/releases/latest)

![A dashboard in LightSheet: the share of households with electricity, by type of locality, region and wealth, with confidence intervals](images/lightsheet.png)

*All pictures on this page show invented data.*

## Which file do I need?

Open the [download page](https://github.com/EDKOMANU/EdSuite-download/releases/latest). The table at its top leads to the newest file of each app.

| App | For | Windows 10 and 11 | Android 8 and later |
|---|---|---|---|
| **EdSuite** | All three in one window, with a tab for each file | `EdSuite-Setup-….exe` | not here |
| **LightWord** | Documents (.docx) and Markdown (.md) | `LightWord-Setup-….exe` | `LightWord-….apk` |
| **LightSheet** | Spreadsheets, survey data, statistics | `LightSheet-Setup-….exe` | `LightSheet-….apk` |
| **LightSlides** | Presentations (.pptx) | `LightSlides-Setup-….exe` | `LightSlides-….apk` |

**On Windows, take EdSuite if you want all three.** Its parts, *Write*, *Sheets* and *Slides*, are the same as LightWord, LightSheet and LightSlides, and so are their files. If you want only one of them, take that app: it is smaller.

**If you have the three apps already,** EdSuite can stand beside them. Its first start copies your reference library, templates, designs and settings from them; after that, each keeps its own. Remove the apps when you no longer need them.

You don't need `latest.json` or the source code files.

## Install

**Windows**

1. Download the `.exe` file and open it. It needs no administrator rights.
2. Windows may say that it protected your PC, because it doesn't know the publisher yet. If you downloaded the file from this page, choose **More info**, then **Run anyway**.

If it says ***Smart App Control* blocked an app that may be unsafe**, there is no *Run anyway*. This Windows 11 setting blocks programs that Microsoft doesn't know yet and that have no certificate, and ours have none. It doesn't mean that something harmful was found. We don't advise switching it off, because it protects your whole computer. A version for the Microsoft Store is on its way and is the one for such a computer; until then, you can use the Android apps.

To remove an app, use Windows **Settings ▸ Apps**.

**Android phone or tablet**

1. Download the `.apk` file and open it.
2. Android asks whether your browser may install apps. Allow it, then press **Install**.

**New versions:** the apps tell you when there is one. On Windows they install it when you say so, and EdSuite opens your files again afterwards; on Android your browser downloads it, and you open the file as you did the first time. You can also look at any time in **File ▸ About**.

Every version, with what changed in it, is on the [releases page](https://github.com/EDKOMANU/EdSuite-download/releases). Take the newest one: it has all the repairs.

## What the apps do

### LightSheet (Sheets in EdSuite): from raw data to a finished table

- Opens Excel, OpenDocument and CSV files, and data from **SPSS, Stata, SAS and R** with its labels. Also Parquet and Arrow, and files with more rows than Excel can hold.
- **Cleaning by clicking:** labels, codes, missing values, duplicates and checks. Every step is kept in a log, and can be run again or turned into a Stata or R script.
- **Survey tables** with weights, strata and clusters: frequencies, crosstabs, indicators by background characteristics, and 95% confidence intervals that allow for the design.
- **Analyses in R without code:** regression, survival, inequality and poverty, imputation, sample size, fertility and mortality rates, life tables and more. You choose the variables, and get the results on a sheet with the R script that made them.
- **Dashboards** with filters, maps and trends, published as one web page that holds the estimates and not the records.
- **Add-ons:** more analyses, from files that other people write. You see the code and what it does before you add one.
- Everyday spreadsheet work too: formulas, charts, sorting, filters, conditional formatting, comments and printing.

### LightWord (Write in EdSuite): long reports and manuscripts

![A report in LightWord, with its headings beside the page and a numbered table](images/lightword.png)

- **Templates** to start from: a report, a policy brief, a journal article, a thesis, a questionnaire and more, or your own.
- Real pages, styles, tables, tab stops, pictures, equations, footnotes, and numbered captions with lists of tables and figures.
- **References:** your own library, citations, and a change of citation style for the whole document.
- **Review:** tracked changes, comments with replies, and comparing two versions of a document.
- **Plagiarism check:** the passages your text shares with your own sources, or with published papers if you tick that, and what still needs a citation or quotation marks. The score is a guide for you: the services that universities use compare with far more texts, and theirs can be higher.
- **Paraphrase (Windows):** a sentence in other words, by an AI model that works on your own computer after one free download of 1.3 GB. It shows the old and the new wording together, because the meaning can change. A paraphrase still needs its citation.
- **Add-ons:** more commands, from files that other people write. The app says what one may do before you add it.
- **Markdown:** opens and saves .md, .qmd and .Rmd files. What you don't change is written back letter for letter.
- Mail merge, reading a PDF beside the document, and turning a PDF into text you can edit. On Windows also scans.

### LightSlides (Slides in EdSuite): slides that follow the report

![A presentation in LightSlides, with a chart of urban and rural households](images/lightslides.png)

- **Slides from a report:** choose tables and figures from a Word report or a workbook. When the report changes, update the slides.
- 17 designs, and you can save the design of any presentation to use again.
- Charts you can edit, tables, shapes, animations and transitions, speaker notes and a speaker's view.

### On a phone

![The three apps on a phone](images/on-a-phone.png)

The same apps fit a phone or a tablet. The longer analyses are more comfortable on a wider screen.

## Your files

- **What you don't change stays as it was.** Parts of a file that an app can't edit are kept as Word, Excel or PowerPoint wrote them.
- On Windows, a copy of a file is kept before it is first overwritten. Unsaved work is offered again if an app closes by accident.
- These are early versions. Keep a copy of important files, and check important results before you publish them.

## Privacy

Your documents and data stay on your device. The apps use the internet only for these things:

- once a day, asking this page for the number of the newest version (you can switch it off in **File ▸ About**)
- downloading an update, when you ask for it
- looking up a reference by its DOI, title or web address, when you add one or read a PDF beside your document
- downloading R packages or the boundaries of a country for a map, when an analysis needs them
- downloading the model for Paraphrase, once, when you ask for it
- **looking for your text in published papers, only when you tick that in the plagiarism check:** this sends short phrases of up to eight words, never the document itself
- what an add-on sends, if you add one that uses the internet; the app names the server first

The whole [privacy policy](PRIVACY.md) names each service and what is sent to it.

## Good to know

- **Word can't open a file you saved with LightWord 0.3.0 or earlier?** Open it in EdSuite or the newest LightWord, which repair it, and save it again. Check the parts you pasted, and where *[reference missing]* stands in yellow, add that citation again.
- **R is optional.** The survey tables and dashboards work without it. The analyses and Chart Studio use the R on your computer. If you have none, they download a version that runs inside the app (about 30 MB, once).
- **Checked against R.** The survey estimates are tested against R's `survey` package.
- **Help is inside the app:** press **F1** in LightSheet or LightSlides, or in Sheets or Slides in EdSuite.

## Questions and problems

[Open an issue](https://github.com/EDKOMANU/EdSuite-download/issues). Say which app and version you use (**File ▸ About**), what you did, and what happened. Everyone can read issues, so please don't attach confidential documents or survey records.

## Built with the work of others

The apps contain open-source fonts and code by many people, among them ProseMirror, PDF.js, JSZip and the Carlito fonts. Whose work is in each app, and on what terms: [LightWord](licences/LightWord.txt), [LightSheet](licences/LightSheet.txt), [LightSlides](licences/LightSlides.txt). EdSuite has all of it.

---

EdSuite, LightWord, LightSheet and LightSlides are independent and have no connection with Microsoft. Word, Excel and PowerPoint are trademarks of Microsoft.

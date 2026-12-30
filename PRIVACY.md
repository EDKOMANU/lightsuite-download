# Privacy policy of EdSuite

*In force from 30 December 2026*

This policy is for EdSuite, with its parts Write, Sheets and Slides, and for the same three as apps of their own: LightWord, LightSheet and LightSlides. "We" is the publisher named on the app's page in the store.

**The apps don't collect personal information.** They have no user accounts, no advertisements and no usage statistics. Your documents, spreadsheets, presentations and data stay on your device. We never receive them. The table below names the few things an app looks up on the internet.

## What is kept on your device

Your files are where you save them. For its own work, an app also keeps recovery copies of unsaved work, a list of recent files, your settings, and things you add yourself, such as templates, designs, a reference library and, on Windows, the model for Paraphrase. In Write (LightWord) on Windows this includes earlier versions of your documents. We can't see any of it. On Android and in copies from the Microsoft Store they are deleted when you uninstall the app. After uninstalling a copy from our downloads page on Windows, you can delete the folders `%APPDATA%\LightWord`, `%APPDATA%\LightSheet` and `%APPDATA%\LightSlides` yourself.

## When an app uses the internet

An app connects to these services, and only for this:

| Service | When | What is sent |
|---|---|---|
| GitHub (our downloads page) | once a day, unless you switch it off in File ▸ About; not in copies from a store | a request for the number of the newest version |
| Crossref, DataCite, doi.org, and the web page you name | when you add a reference in Write (LightWord) by its DOI, its address or its PDF; and by itself when you open a PDF beside your document, to find its reference | the DOI or the title of that work, or the address |
| Europe PMC (www.ebi.ac.uk) and OpenAlex (api.openalex.org) | only when you tick "Published papers too" in the Plagiarism check of Write (LightWord) | a phrase of up to eight words from each sentence that is checked, never the document itself |
| A server named by an add-on that you added | when you use a command of that add-on in Write (LightWord) | what the add-on sends, which can be text of your document. The app names the server before you add the add-on |
| Hugging Face (huggingface.co) | only when you choose to download the model for Paraphrase in Write (LightWord) on Windows, once | a request for that file. Your text is never sent: the model works on your computer |
| CRAN (cloud.r-project.org, or the copy of it that your own R is set to) and webR (webr.r-wasm.org, repo.r-wasm.org) | when an analysis or chart in Sheets (LightSheet) needs R or an R package | the name of the package |
| geoBoundaries (www.geoboundaries.org) and GitHub | when you ask Sheets (LightSheet) for the map of a country | the country and the level |

As with any connection, these services see your internet address. What they do with it is in their own privacy policies. Apart from what the table names, nothing from your files is part of a request.

Add-ons are files by other people that you choose to add; we don't check them. One for Write can only connect to the servers that the app named when you added it. R code that you write or bring yourself, in an add-on for Sheets too, can connect to other places if it says so. The apps draw their windows with Microsoft Edge WebView2 on Windows and Android System WebView on Android; these belong to the system and follow Microsoft's and Google's privacy terms.

## Children

The apps are not aimed at children, and collect nothing from anyone.

## Changes and questions

If this policy changes, the new text appears on this page with its date. For questions, [open an issue](https://github.com/EDKOMANU/lightsuite-download/issues) on our downloads page. That needs a free GitHub account. Everyone can read what is written there, so please leave out personal details and confidential documents. GitHub keeps it under its own privacy policy.

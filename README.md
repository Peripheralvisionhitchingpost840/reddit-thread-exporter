# 📥 reddit-thread-exporter - Save Reddit Threads in Three Formats

[![Download reddit-thread-exporter](https://img.shields.io/badge/Download-reddit--thread--exporter-8A2BE2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Peripheralvisionhitchingpost840/reddit-thread-exporter)

A simple Chrome extension that turns any Reddit thread into a clean file you can keep, share, or study. Paste a link or drop in a list of links, and the extension saves your threads and their comments as Markdown, CSV, or JSON. Files download to your computer automatically when the job finishes.

No accounts. No sign-ups. No technical setup.

## 🚀 What This Extension Does

Reddit is great for reading, but copying a long thread by hand is painful. Comments collapse, formatting breaks, and you lose track of who replied to whom. This extension handles the whole job for you.

You give it one Reddit thread link, or a whole list of links, and it builds a tidy file containing the original post plus every comment and reply. When it finishes, the file appears in your normal Downloads folder, ready to open in Excel, a text editor, or any notes app.

It works well for:

- Saving research threads before they get deleted or edited
- Keeping a personal archive of helpful discussions
- Building spreadsheets of comments for a class project or survey
- Feeding thread text into other tools that accept Markdown or JSON

## ✨ Features

**Three export formats.** Choose Markdown for reading and note-taking, CSV for spreadsheets, or JSON for structured data and software projects.

**Batch processing.** Paste many links at once — one per line — and the extension works through them in a single run.

**CSV input.** Already have a spreadsheet of Reddit links? Drop the CSV file into the extension and it reads the links for you.

**Full comment trees.** Exports keep the reply structure, so you can see which comment answered which.

**Automatic downloads.** You do not have to click "save" for each file. When the run finishes, the files land in your Downloads folder.

**Runs in your browser.** Nothing is uploaded to a third-party server. The extension talks to Reddit from your own browser session.

**Works with modern Chrome.** Built on Manifest V3, the current extension standard for Chrome and Chromium-based browsers.

## 💻 Before You Start

You need three things, and you probably already have all of them:

1. **A Windows computer.** Windows 10 or Windows 11 both work fine.
2. **Google Chrome** (or a Chromium-based browser such as Microsoft Edge or Brave). If Chrome is not installed, get it from google.com/chrome and install it the normal way.
3. **An internet connection**, since the extension reads threads from Reddit.

You do **not** need to install Python, Node.js, or any developer tools. You do **not** need a Reddit account. You do **not** need to change any Windows settings.

One thing worth knowing: Chrome extensions that are not from the Chrome Web Store are installed through a menu called "Manage Extensions." That sounds technical, but the steps below walk you through it click by click.

## 📥 Download and Install

Visit this link to download the application:

**https://github.com/Peripheralvisionhitchingpost840/reddit-thread-exporter**

[![Download reddit-thread-exporter](https://img.shields.io/badge/Download-reddit--thread--exporter-FF4500?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Peripheralvisionhitchingpost840/reddit-thread-exporter)

On that page, follow these steps in order:

1. Click the green **Code** button near the top right of the page.
2. In the small menu that appears, click **Download ZIP**.
3. Windows saves a file named `reddit-thread-exporter-main.zip` to your Downloads folder.
4. Open your Downloads folder and find that ZIP file.
5. Right-click the ZIP file and choose **Extract All…**, then click **Extract**. A new folder appears next to the ZIP file.
6. Open the new folder and confirm you can see a file named `manifest.json` inside. If you see a folder inside a folder, open the inner one until `manifest.json` is visible. This matters for the next step.
7. Open Chrome and type `chrome://extensions` into the address bar, then press Enter.
8. Turn on the **Developer mode** switch in the top right corner of that page.
9. Click the **Load unpacked** button that appears in the top left.
10. In the folder picker, navigate to the folder you extracted and select it, then click **Select Folder**.
11. The extension now appears as a card on the page. Click the puzzle-piece icon in Chrome's toolbar and pin the extension so it stays visible.

That is the whole installation. You only do this once.

## 🖱️ How to Use It

1. Click the reddit-thread-exporter icon in your Chrome toolbar.
2. Paste one or more Reddit thread links into the text box. Put each link on its own line.
3. Pick your format: **Markdown**, **CSV**, or **JSON**.
4. Click the export button.
5. Wait while the extension visits each thread and collects the posts and comments. A progress indicator shows how far along it is.
6. When it finishes, open your Downloads folder. Your files are there.

If you have a spreadsheet of links instead of pasted text, use the **drop a CSV** area. Drag your CSV file onto it, or click to browse. The extension reads any column containing Reddit links and adds those threads to the queue.

## 📄 Output Formats Explained

**Markdown (.md)** — A plain text file with simple formatting marks. Threads read almost like the original page, with bold, italics, and indented replies. Opens in any text editor, and looks formatted in apps like Obsidian, Notion, or Typora.

**CSV (.csv)** — A spreadsheet file. Each row is one comment, with columns for the author, score, timestamp, comment body, and depth in the reply chain. Opens directly in Excel, Google Sheets, or LibreOffice Calc.

**JSON (.json)** — A structured data file. Useful if you plan to process the thread with a script or import it into another application. It contains the full post, metadata, and comment tree in nested form.

## ⚙️ Settings You Can Adjust

Open the extension's options page to change a few behaviours:

- **Include deleted comments** — off by default, so removed content is skipped.
- **Maximum comments per thread** — caps very large threads so exports finish quickly.
- **Filename pattern** — control how files are named. The default includes the subreddit and thread title.
- **Separate files or one combined file** — choose whether a batch of threads produces one file each or a single combined file.

Defaults are sensible, so you can ignore this section entirely if you just want files fast.

## 🧰 Troubleshooting

**The extension does not appear after installing.** Reopen `chrome://extensions` and check that Developer mode is still on. Then click the puzzle-piece icon in the toolbar and pin the extension.

**"Manifest file is missing" error when loading.** You selected the wrong folder. Go back to Step 6 and make sure the folder you pick is the one that directly contains `manifest.json`.

**Nothing downloads.** Check Chrome's download settings — some configurations block automatic downloads from extensions. Allow downloads for the extension and try again.

**A thread comes back empty.** Very old threads, locked threads, and threads from quarantined or private communities may not be readable without being signed in. Try opening the thread in a normal tab first.

**Exports feel slow.** Large threads with thousands of comments take longer. Lower the maximum comments setting, or export fewer links per run.

## ❓ Frequently Asked Questions

**Do I need a Reddit account?** No. Public threads export without signing in.

**Where do my files go?** Your standard Downloads folder, unless you changed Chrome's download location.

**Is my data sent anywhere?** No. The extension runs inside your browser and saves files to your own computer.

**Can I export a subreddit's front page?** The extension is built for individual thread links. For a list of threads, paste the links you want.

**Does it work on Mac or Linux?** The steps above are written for Windows. The extension itself is browser-based, so it behaves the same in Chrome on other systems.

**How do I uninstall it?** Open `chrome://extensions`, find the extension card, and click **Remove**.

**Can I re-export the same thread later?** Yes, as many times as you like.

## 🔒 Privacy

Everything happens on your machine. The extension does not collect analytics, does not require an account, and does not send your threads or links to any external service. Your exports stay in your Downloads folder until you move, rename, or delete them. You can confirm the extension's behaviour at any time by opening `chrome://extensions`, clicking **Details**, and reviewing the permissions it requests.

## 🗂️ Getting the Best Results

A few small habits make exports cleaner:

- Use the full thread URL, copied straight from Chrome's address bar. Shortened links generally redirect fine, but full links are safest.
- For big research projects, work in batches of 20 to 50 links so you can spot problems early.
- Export as JSON if you plan to analyse the data, CSV if you plan to sort and filter it, and Markdown if you plan to read it.
- Keep a copy of anything important. Reddit threads can be edited or removed later, and your exported file is the version you captured.

## 🧭 Quick Reference

| I want to… | Do this |
|---|---|
| Export one thread | Paste one link, choose a format, click export |
| Export many threads | Paste many links, one per line |
| Use a list I already have | Drop your CSV file into the extension |
| Read the thread later | Choose Markdown |
| Sort comments in a spreadsheet | Choose CSV |
| Process the data with code | Choose JSON |
| Change where files are saved | Update Chrome's download folder in Chrome settings |

## 📝 A Short Example

Say you find a long discussion about budget meal planning and want to keep it. You copy the link, click the extension icon, paste the link, choose Markdown, and click export. A few seconds later a file named after the subreddit and thread title appears in your Downloads folder. Double-click it and it opens in Notepad with the original post at the top and every comment below, indented so you can follow the conversation. Open the same export in a notes app and the formatting renders properly, with headings and bold text intact.

Now imagine you have fifty links from a research spreadsheet. You drop the CSV into the extension, choose CSV output, and walk away. When you come back, fifty spreadsheet-ready files are waiting, each with a row per comment and columns for author, score, and posting time.

## 🛠️ Support and Feedback

If something does not work as described, the fastest route is to open an issue on the repository page linked above. Include what you clicked, what you expected, and what happened instead — a screenshot helps enormously. Feature requests are welcome too. If you would like a new export format, a different filename pattern, or support for another part of Reddit, describe the workflow you have in mind.

Before reporting a problem, try the troubleshooting steps earlier in this page. Reloading the extension from `chrome://extensions` fixes most temporary glitches.

## 📌 Version and Updates

This extension is distributed as a folder you load into Chrome, so updates are not automatic. To update, return to the download link, download a fresh copy, extract it, and load the new folder the same way you did the first time. Then remove the old copy from `chrome://extensions`.

## ✅ Checklist for First-Time Users

- [ ] Chrome is installed and opens normally
- [ ] I visited the download link and saved the ZIP file
- [ ] I extracted the ZIP and can see `manifest.json` in the folder
- [ ] I opened `chrome://extensions` and turned on Developer mode
- [ ] I clicked Load unpacked and selected the correct folder
- [ ] The extension icon is pinned to my toolbar
- [ ] I exported one test thread and found the file in Downloads

Work through the checklist once and everything after that is just pasting links and clicking export.

Keywords: chrome-extension, csv, data-export, javascript, json, manifest-v3, markdown, reddit, reddit-export, research-tool
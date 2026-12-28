# Privacy

Last changed: 28 December 2026, for Deskfluff 1.2

**Deskfluff uses the internet for two things only.** Once a day it asks GitHub whether there is a new version, and you can switch that off. If you have a key for Deskfluff Plus, it asks the shop whether the key is good; what is sent then is listed under "If you buy Plus". There is no account, there are no ads and there is no tracking. Everything else below happens on your Mac.

## What it looks at

- **Claude:** Deskfluff reads the files that Claude keeps on your Mac about its sessions (`~/.claude/sessions`): the name of the session, its folder, and whether it is working or waiting. While Claude works, it also reads the end of the session's own record (`~/.claude/projects`) to see which tool was used last, so that the animal can type, read or search, and when an answer ends, whether it was finished, broken off by an error or stopped by you. That record contains your conversation. Deskfluff keeps none of its text.
- **ChatGPT, Codex, Gemini (Antigravity), the Grok Build app (Cursor), GitHub Copilot and the other tools under Settings > AI tools, if you connect them:** the tool tells Deskfluff when a job starts, ends or waits for you. What arrives can contain your message; Deskfluff takes only the folder name, the kind of tool and the state from it.
- **Which of these tools are on your Mac:** Deskfluff looks whether their apps or their folders in your home folder are there, so that it can list them, and which of their apps are open or were used last, so that it can come and go with them and knows where a file should go. It opens nothing in them for that.
- **Web chats, if you add the browser extension:** the extension sees that a request to chatgpt.com, claude.ai, gemini.google.com, perplexity.ai, grok.com or chat.deepseek.com starts and ends. It doesn't read what is in it, and has no access to the page. It gives Deskfluff three things: which site, a number for the tab, and working, finished or broken off. This goes straight to the app on your Mac, never over the internet. The extension itself keeps nothing. What it learns is used only to show you this, and is never sold or passed on; its use of the data follows the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/limited-use), including the Limited Use requirements, and [Mozilla's Add-on Policies](https://extensionworkshop.com/documentation/publish/add-on-policies/). In Firefox the extension comes from Mozilla's site, and Firefox gets its updates from there.
- **Windows:** if you let it jump onto windows, when you put it down on one, or when you drop a file on it, Deskfluff asks macOS where windows are. It doesn't see what is in them, and doesn't ask for permission to record the screen.
- **Whether somebody is there:** its eyes follow the mouse pointer, so it asks macOS where that is. Before it speaks up by itself, about the new week or about a glass of water, it also asks whether the mouse or the keyboard was used in the last minute, so that it doesn't talk to an empty chair. It never learns which keys. None of this is stored.
- **Your first name,** as written in your Mac account, to greet you. It isn't stored.
- **Files you drop on it:** Deskfluff puts them on the clipboard for the chat app, and then puts back what was there before when macOS allows it. It doesn't open them and keeps no record of them.

## What it keeps

On your Mac only, in the settings `io.github.deskfluff` and in the folder `~/Library/Application Support/Deskfluff`:

- your choices, such as language, animal, the name you gave it, size, outfit and what stands beside the animal, and until it has asked you once whether it should start with your Mac, the day for that question
- the number of the newest version, when it was last looked up, and which news you have already been told, so that nothing is said twice
- finished jobs for the notebook and the diary: **the name of the session or folder**, when it was, how long it took, and the treasure
- focus rounds: day, number and minutes
- for Plus: when your free days started and when they were last used, your key, the shop's number for this Mac, and when the key was last checked. This is kept twice, in the settings and in a small file called `plus` in the data folder
- the present state of connected AIs: tool, folder name, state, the times it began and last changed, the number the tool gave the session and the number of its process on your Mac. These are deleted when they are no longer needed.
- when each connected AI was last heard from, so that the settings can show whether the connection works: only the time, as the date of an empty file. It is deleted when you disconnect.

Job names can say something about you, and the notebook and the diary show them. Think of that when you share a picture of them.

**The picture of the week** has no job names on it: only the days, numbers, treasures, the animal and the name you gave it. Deskfluff draws it on your Mac when you open that page and sends it nowhere. Copy, Save and Share do what you choose; for Share a file is put into the temporary folder of your Mac, and only the app you pick in the list of macOS gets it.

## Looking for a new version

About once a day Deskfluff asks GitHub for the number of the latest version. The question is the same for everybody: it says only that Deskfluff is asking, and nothing about you, your Mac, your AI or the version you have. As with every internet connection, GitHub sees your internet address. Deskfluff takes only the version number from the answer and compares it on your Mac.

If there is a newer one, the animal tells you once. Nothing is downloaded or installed by itself. You can switch this off under **Settings > General > Tell me about new versions**, and then Deskfluff doesn't ask.

## If you buy Plus

You buy the key in your browser, from [Polar](https://polar.sh), which sells it as the merchant and takes the payment. What you type there goes to Polar, under [Polar's privacy policy](https://polar.sh/legal/privacy-policy). The maker of Deskfluff sees the order there, with your name, your e-mail address and your country, but not your card number.

Deskfluff itself then sends Polar only this:

- when you type in the key: the key, the model of your Mac (such as `Mac16,12`) and a scrambled number made from your Mac's hardware number and your account number on it. The number ties the key to this Mac; the original can't be worked out from it
- about once a day, in the background and without asking you anything: the key, the scrambled number and the shop's number for that Mac
- when you remove the key from a Mac: the key and the shop's number for that Mac

As with every internet connection, Polar also sees your internet address. Nothing about you, your AI, your jobs or your files is sent. Without internet Plus stays open for 30 days.

## What it changes

Only what you say yes to: a few lines in the settings file of an AI tool, with a copy of the file from before beside it, or one small file of its own for that tool (Deskfluff names the file when it asks you), a small file that lets your browser talk to Deskfluff, and the entry that starts Deskfluff with your Mac. Each can be turned off in the settings.

## Deleting everything

The steps are under "How do I remove Deskfluff?" in the [README](README.md#questions).

## If you write an e-mail

[deskfluff.app@gmail.com](mailto:deskfluff.app@gmail.com) is a Gmail address. What you send there is used only to answer you, and is deleted when you ask for it.

## Others

You download Deskfluff from GitHub, and questions are asked there too. [GitHub's own privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) applies to that.

If a later version sends anything else, this page will say so before that version comes out.

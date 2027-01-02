# Privacy

Last changed: 2 January 2027, for Deskfluff 1.4 on Mac and Windows. This page [in Turkish](PRIVACY.tr.md).

**Deskfluff uses the internet for two things only.** Once a day it asks GitHub whether there is a new version, and you can switch that off. If you have a key for Deskfluff Plus, it asks the shop whether the key is good; what is sent then is listed under "If you buy Plus". The edition from the Microsoft Store does only the second one, because the Store brings its updates. There is no account, there are no ads and there is no tracking. Everything else below happens on your computer.

This page names the places on a Mac. What is different on a PC stands under "On Windows".

## What it looks at

- **Claude:** Deskfluff reads the files that Claude keeps on your computer about its sessions (`~/.claude/sessions`): the name of the session, its folder, and whether it is working or waiting. While Claude works, it also reads the end of the session's own record (`~/.claude/projects`) to see which tool was used last, so that the animal can type, read or search, and when an answer ends, whether it was finished, broken off by an error or stopped by you. That record contains your conversation. Deskfluff keeps none of its text. This is on from the start; press **Disconnect** beside Claude under **Settings > AI tools**, and Deskfluff opens none of these files.
- **ChatGPT, Codex, Gemini (Antigravity), the Grok Build app (Cursor), GitHub Copilot and the other tools under Settings > AI tools, if you connect them:** the tool tells Deskfluff when a job starts, ends or waits for you. What arrives can contain your message; Deskfluff takes only the folder name, the kind of tool and the state from it.
- **Which of these tools are on your computer:** Deskfluff looks whether their apps or their folders in your home folder are there, so that it can list them, and which of their apps are open or were used last, so that it can come and go with them and knows where a file should go. It opens nothing in them for that. To know whether a tool is connected, it looks in that tool's settings file for its own lines, and keeps nothing else of it.
- **Web chats, if you add the browser extension:** the extension sees that a request to chatgpt.com, claude.ai, gemini.google.com, perplexity.ai, grok.com or chat.deepseek.com starts and ends. It doesn't read what is in it, and has no access to the page. It gives Deskfluff three things: which site, a number for the tab, and working, finished or broken off. This goes straight to the app on your computer, over the browser's own bridge or, for the edition from the Microsoft Store, over the address `127.0.0.1`, which never leaves the computer. It never goes over the internet. The extension itself keeps nothing. What it learns is used only to show you this and to count the finished answers in your notebook and your diary, and is never sold or passed on; it doesn't work in private windows; its use of the data follows the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/limited-use), including the Limited Use requirements, and [Mozilla's Add-on Policies](https://extensionworkshop.com/documentation/publish/add-on-policies/). In Firefox the extension comes from Mozilla's site, and Firefox gets its updates from there.
- **Where windows are:** if you let it jump onto windows, when you put it down on one, when you drop a file on it, or while it shows you the way beside System Settings, Deskfluff asks the system where windows are. It doesn't see what is in them, and doesn't ask for permission to record the screen.
- **Whether somebody is there:** its eyes follow the mouse pointer, so it asks the system where that is. Before it speaks up by itself, about the new week or about a glass of water, it also asks whether the mouse or the keyboard was used in the last minute, so that it doesn't talk to an empty chair. It never learns which keys. None of this is stored.
- **Your first name,** as written in your account on the computer, to greet you. It isn't stored.
- **Files you give it:** While you drag a file anywhere, Deskfluff notices that there is one, not which one, and looks up. Files that you drop on it, or choose under **Settings > Files**, it puts on the clipboard for the chat app, presses ⌘V there for you if you have allowed it, and then puts back what was there before when the system allows it; a password from a password manager it doesn't put back. If no chat is open, it opens the chat app and hands them over there. It doesn't open them itself and keeps no record of them.

## What it keeps

On your computer only: on a Mac in the settings `io.github.deskfluff` and in the folder `~/Library/Application Support/Deskfluff`:

- your choices, such as language, animal, the name you gave it, size, outfit and what stands beside the animal, until it has asked you once whether it should start with your computer, the day for that question, and the day from which it may ask you once for a star on GitHub
- the number of the newest version, when it was last looked up, and which news you have already been told, so that nothing is said twice
- finished jobs for the notebook and the diary: **the name of the session or folder**, when it was, how long it took, and the treasure
- focus rounds: day, number and minutes
- for Plus: when your free days started and when they were last used, your key, the shop's number for this computer, and when the key was last checked. This is kept twice, in the settings and in a small file called `plus` in the data folder
- the present state of connected AIs: tool, folder name, state, the times it began and last changed, the number the tool gave the session and the number of its process on your computer. These are deleted when they are no longer needed.
- when each connected AI was last heard from, so that the settings can show whether the connection works: only the time, as the date of an empty file. It is deleted when you disconnect.

Job names can say something about you, and the notebook and the diary show them. Think of that when you share a picture of them. The bubble shows them too; under **Settings > General** you can have it name only the tool.

**The picture of the week** has no job names on it: only the days, numbers, treasures, the animal and the name you gave it. Deskfluff draws it on your computer when you open that page and sends it nowhere. Copy, Save and Share do what you choose; for Share a file is put into the temporary folder of your computer, and only the app you pick in the system's list gets it.

## On Windows

Everything on this page holds for a PC too. This is what differs:

- **Where it keeps things:** all of it is in one folder, `%LOCALAPPDATA%\Deskfluff`, with the settings in the file `settings.plist`. In the edition from the Microsoft Store, Windows keeps that folder inside the app's own storage.
- **Files you give it:** Deskfluff presses Ctrl+V in the chat app, only right after you drop or choose a file and only when that app is in front. Windows doesn't ask you for a permission for this.
- **If you use a key for Plus,** it sends the model of your PC as its maker named it, and a scrambled number made from the number that Windows gave itself when it was installed and the number of your account. The originals can't be worked out from it.
- **What it changes:** if you connect the web chats, an entry in the registry lets your browser find Deskfluff. The file from GitHub also adds itself to the Start menu and to the list of installed apps. The edition from the Microsoft Store writes no such entry; while the web chats are connected, it listens at the address `127.0.0.1` for the extension and answers nobody else.

**If you got it from the Microsoft Store,** Microsoft shows me figures about the app, for example how often it was installed and whether it crashed, and the reviews people write. They come from Microsoft and not from Deskfluff, and [Microsoft's privacy statement](https://privacy.microsoft.com/privacystatement) applies to them.

## Looking for a new version

About once a day Deskfluff asks GitHub for the number of the latest version. The question is the same for everybody: it says only that Deskfluff is asking, and nothing about you, your computer, your language, your AI or the version you have. As with every internet connection, GitHub sees your internet address. Deskfluff takes only the version number from the answer, and whether that version repairs a weakness, and compares it on your computer.

If there is a newer one, the animal tells you once; if it repairs a weakness, again every three days until you have it. Nothing is downloaded or installed by itself. If you click on the news, Deskfluff fetches the new version from GitHub, checks that it is signed with our key, and takes its place; nothing about you is sent then either. You can switch this off under **Settings > About > Tell me about new versions**, and then Deskfluff doesn't ask. The edition from the Microsoft Store never asks.

## If you buy Plus

You buy the key in your browser, from [Polar](https://polar.sh), which sells it as the merchant and takes the payment. What you type there goes to Polar, under [Polar's privacy policy](https://polar.sh/legal/privacy-policy). The maker of Deskfluff sees the order there, with your name, your e-mail address and your country, but not your card number, and, once you use the key, the model and the scrambled number of your computers and when the key was checked. I look at that only when you ask me for help. Polar is a company in the USA.

Deskfluff itself then sends Polar only this:

- when you type in the key: the key, the model of your computer (such as `Mac16,12`) and a scrambled number, on a Mac made from its hardware number and your account number on it. The number ties the key to this computer; the original can't be worked out from it. It stays the same for this computer, so that the shop recognizes it
- about once a day, in the background and without asking you anything: the key, the scrambled number and the shop's number for that computer
- when you remove the key from a computer: the key and the shop's number for that computer

As with every internet connection, Polar also sees your internet address. Your name, your jobs, your files and which AI you use are not sent. Without internet Plus stays open for 30 days.

## What it changes

Only what you say yes to: a few lines in the settings file of an AI tool, with a copy of the file from before beside it, or one small file of its own for that tool (Deskfluff names the file when it asks you), a small file that lets your browser talk to Deskfluff, and the entry that starts Deskfluff with your computer. Each can be turned off in the settings. When you disconnect a tool, the copy goes too, because keys of yours can stand in it. Only if the tool has changed its file in the meantime does the copy stay there; its name ends in `.deskfluff-backup`, and you can delete it.

## How long it is kept, and how you take a yes back

What Deskfluff keeps stays on your computer until you delete it; only the present state of the AIs, and days in the diary older than 60 weeks, go away by themselves. You can look at it and delete it at any time, in the places named above. Deskfluff gives nobody a copy, but whoever can use your account on the computer can read it too. The little that it sends goes over an encrypted connection.

You can take back each yes in the settings:

- **An AI tool or the web chats:** press **Disconnect** under **AI tools**. From then on it tells Deskfluff nothing more. The last line there takes back all of them at once.
- **The look for new versions:** switch it off under **About**. From then on Deskfluff doesn't ask GitHub.
- **Your key:** choose **Remove from this Mac** or **Remove from this PC** under **Deskfluff Plus**. From then on Deskfluff doesn't ask the shop.

Claude on your computer needs no connecting: Deskfluff looks at its files for as long as it runs, until you press **Disconnect** beside Claude or quit Deskfluff.

## Deleting everything

The steps are under "How do I remove Deskfluff?" in the [README](README.md#questions).

## If you write an e-mail

[deskfluff.app@gmail.com](mailto:deskfluff.app@gmail.com) is a Gmail address. What you send there is used only to answer you, and is deleted a year after the last answer, or earlier when you ask for it.

## Who is responsible, why it is allowed, and your rights

Deskfluff is made by one person, demirbase, in Turkey: [deskfluff.app@gmail.com](mailto:deskfluff.app@gmail.com). What stays on your computer nobody else gets, me included. Of what does reach me:

- **Your order and your key** are used to give you what you bought. They are kept as long as the key works, and after that as long as the law wants orders to be kept.
- **Your e-mails** are used to answer you, because you asked.
- **The look for new versions** is there so that you hear of corrections. You can switch it off.

You can ask what I have about you, and have it corrected, deleted, limited or given to you, and you can object to it. Write to the address above; you get an answer within 30 days, and it costs nothing. You can also complain to the data protection authority of your country. In Turkey that is the Personal Data Protection Authority (KVKK).

Deskfluff is made for people who work with AI tools, not for children under 13.

## The website

Deskfluff's website sets no cookies, counts nobody and loads nothing from others. It lies on GitHub Pages, and GitHub notes the internet addresses of visitors for security.

## Others

You download Deskfluff from GitHub or from the Microsoft Store, and questions are asked on GitHub. [GitHub's own privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) applies to that.

If a later version sends anything else, this page says so before that version comes out, and what is new about it stands in the notes of the version.

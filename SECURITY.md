# Security

Only the [latest version](https://github.com/demirbase/deskfluff/releases/latest) gets fixes.

If you find a way in which Deskfluff could harm the people who use it, please don't write it in a public issue. Use **[Report a vulnerability](https://github.com/demirbase/deskfluff/security/advisories/new)** instead: only the maker sees it. Without a GitHub account, write to [deskfluff.app@gmail.com](mailto:deskfluff.app@gmail.com). Say what you did, what happened, your version of macOS or Windows and the Deskfluff version, which is at the bottom of its settings. Leave out keys, passwords and chats.

You hear from me within a week. Trying things out on your own computer, with your own accounts, is welcome, and nobody who does it in good faith has anything to fear from me. Please wait with publishing it until it is repaired, at most 90 days. A repair is free, comes without waiting for the next larger version, and is named in the notes of the version.

What Deskfluff may do on your computer, so that you can tell what is unusual:

- It reads and changes only what [PRIVACY.md](PRIVACY.md) lists.
- By itself it connects to two addresses only: `api.github.com`, about once a day, for the number of the newest version (you can switch that off), and `api.polar.sh`, if you use a key for Plus. It downloads and installs nothing.
- On a Mac, with the Accessibility permission (called System & App Protection Override from macOS 27.3 on), it presses ⌘V right after you drop a file on it, and nothing else. On Windows it presses Ctrl+V, at the same moment only.
- On a Mac it is signed with macOS's hardened runtime, so that other programs can't load their code into it. On Windows it takes the parts of Windows it needs from Windows' own folder only.
- The file for Windows has no signature yet. Compare its checksum, as the [README](README.md) shows, and get it from nowhere but this page. The edition from the Microsoft Store is signed by Microsoft.
- The edition from the Microsoft Store listens at `127.0.0.1` for the browser extension while the web chats are connected. That address can't be reached from outside the computer; Deskfluff takes three small facts from its own extension there and answers nobody else.

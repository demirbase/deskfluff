# Security

Only the [latest version](https://github.com/demirbase/deskfluff/releases/latest) gets fixes.

If you find a way in which Deskfluff could harm the people who use it, please don't write it in a public issue. Use **[Report a vulnerability](https://github.com/demirbase/deskfluff/security/advisories/new)** instead: only the maker sees it. Without a GitHub account, write to [deskfluff.app@gmail.com](mailto:deskfluff.app@gmail.com). Say what you did, what happened, your macOS version and the Deskfluff version, which is at the bottom of its settings. Leave out keys, passwords and chats.

What Deskfluff may do on your Mac, so that you can tell what is unusual:

- It reads and changes only what [PRIVACY.md](PRIVACY.md) lists.
- By itself it connects to two addresses only: `api.github.com`, about once a day, for the number of the newest version (you can switch that off), and `api.polar.sh`, if you use a key for Plus. It downloads and installs nothing.
- With the Accessibility permission (called System & App Protection Override from macOS 27.3 on) it presses ⌘V right after you drop a file on it, and nothing else.
- It is signed with macOS's hardened runtime, so that other programs can't load their code into it.

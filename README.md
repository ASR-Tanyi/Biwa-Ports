# Biwa Ports

Game ports for [Biwa](https://github.com/ASR-Tanyi/Biwa): one folder per game, named `<short name>_<title ID>` (so two games with the same short name never meet), each a `port.json`
profile, and later `hooks/` (C or C++) and `notes.md`. Kept out of Biwa because each one names a game.
No game data goes here: no modules, RomFS files, keys or lifted C.

Start a port from a work folder:

    biwa port init <work> <this repo>/<short name>_<title ID>

Build and run a game (Windows, Biwa built with the win-release preset; llvm-mingw's clang and Ninja on PATH):

    biwa extract -k prod.keys -o <work> -j 4 <base .nsp> <update .nsp>
    biwa build <this repo>/<short name>_<title ID> <work>
    <work>/build/<title id>.exe <work>    (--headless, --present-mode fifo|mailbox|immediate)

| Folder | Title ID | Version |
|---|---|---|
| eow_01008CF01BAAC000 | 01008CF01BAAC000 | 1.1.0 |

# MyOS

MyOS is a desktop operating system for 64-bit PCs, written from scratch: its own kernel, drivers and desktop. It runs its own programs and,
with the help of Wine, many unmodified Windows programs.

This is the place for finished files. The source code of MyOS is not published here.

## Updates

You do not have to download anything by hand: MyOS looks for new versions by itself and offers them in **Settings > Update**.

- [`latest.txt`](latest.txt) describes the newest version. This file and all packages are signed; MyOS checks the signature before it installs anything.
- The packages (`.myu`) are under [Releases](../../releases). For a computer without Internet, copy the package that starts from your version
  (`...-from-VERSION.myu`) to a stick and choose **Settings > Update > Install from a file ...** in MyOS.
- Every update can be undone on the same page.

GitHub adds archives called "Source code" to every release automatically. They only contain a short text.

## Parts of other projects

MyOS contains parts of other projects, among them Wine (LGPL 2.1 or later), Mesa 3D (MIT), FreeType, BearSSL, zlib, libpng and libjpeg.
**Settings > About > Licences** in MyOS shows all of them with their licences. The source code of the Wine parts, including the changes made for
MyOS, is available on request: please open an issue here.

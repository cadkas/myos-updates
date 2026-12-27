# MyOS

MyOS is a modern desktop operating system for 64-bit PCs and virtual machines. It combines a fast kernel of its own and a clear user interface
with the ability to run Windows programs. Updates, encryption, user accounts and a firewall are built in.

This is the place for finished files. The source code of MyOS is not published here.

## Updates

You do not have to download anything by hand: MyOS looks for new versions by itself and offers them in **Settings > Update**.

- [`latest.txt`](latest.txt) describes the newest version. This file and all packages are signed; MyOS checks the signature before it installs anything.
- The packages (`.myu`) are under [Releases](../../releases). For a computer without Internet, copy the package that starts from your version
  (`...-from-VERSION.myu`) to a stick and choose **Settings > Update > Install from a file ...** in MyOS.
- Every update can be undone on the same page.

GitHub adds archives called "Source code" to every release automatically. They only contain a short text.

## Copyright

Copyright (c) 2026-2027 by Christian Kassler, CAD-KAS Kassler Computersoftware GbR, https://www.cadkas.com

MyOS contains parts of other projects, among them Wine (LGPL 2.1 or later), Mesa 3D (MIT), FreeType, BearSSL, zlib, libpng and libjpeg.
**Settings > About > Licences** in MyOS shows all of them with their licences.

The source code of the Wine parts, with all changes made for MyOS, is public: **[cadkas/myos-wine](https://github.com/cadkas/myos-wine)**.

Windows is a trademark of Microsoft Corporation. MyOS is not affiliated with Microsoft.

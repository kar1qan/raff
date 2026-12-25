<div align="center">

**English** · [العربية](README.ar.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md)

# Raff · رفّ

**Your paper books, on a 3D shelf that looks like yours.**

[**Download for Windows**](../../releases/latest) · free · Windows 10 and 11, 64-bit

<img src="images/shelf.jpg" alt="A wooden 3D shelf holding photographed books at their real sizes" width="860">

</div>

*Raff* (رفّ) is the Arabic word for "shelf".

## The idea

Most library apps turn your books into a list of small, identical thumbnails. The books on your wall are not identical: one is tall, one is thin, one has a cracked spine you recognise from across the room.

Raff keeps that. You photograph your own copy, front, spine and back, and it stands on a 3D shelf at its real size, with your rating, review and notes inside it.

## What it does

| | |
| --- | --- |
| **Photograph a book** | Take the photos with your phone and they arrive on the computer. Raff finds the edges, straightens the cover and corrects the light. You can adjust all of it by hand. |
| **Real sizes** | Raff looks for the dimensions of your edition, so a pocket paperback stands lower than a hardcover. If none are found, choose a common format or type them in. |
| **A book you can turn** | See the front, spine and back, then open it: your review is on the first page. |
| **Reviews and notes** | Rate, write in a quiet full-screen room, collect quotes with page numbers, and export to Word, PDF or plain text. |
| **Read a PDF** | Attach a PDF to a book and read it in the app with turning pages, left to right or right to left. |
| **Arrange it your way** | Drag books along the shelves; stand, lean or lay them flat; or arrange a whole shelf in one click, as a row, in stacks or mixed. Name your shelves, and choose one of eight finishes in day or evening light. |
| **Boxes, not a bin** | A book you take off the shelf goes into a cardboard box with its photos and notes. Bring it back whenever you like. |
| **Listen** | Play free recordings of public-domain books from LibriVox, or a YouTube recording in YouTube's own player. |
| **On your phone** | Open the whole library in your phone's browser over your own Wi-Fi. |
| **Search** | By title, author or your own notes. Only the matching books stay on the shelf. |

<p align="center"><img src="images/crop.jpg" alt="Cropping a cover photo by its four corners" width="49%"> <img src="images/review.jpg" alt="An open book with a review on its first page" width="49%"></p>
<p align="center"><img src="images/menu.jpg" alt="The options of a book, in a glass sheet beside it" width="49%"> <img src="images/reader.jpg" alt="Reading a PDF as an open book" width="49%"></p>
<p align="center"><img src="images/arrange.jpg" alt="Books arranged in stacks with one click" width="49%"> <img src="images/boxes.jpg" alt="Cardboard boxes holding the books taken off the shelves" width="49%"></p>
<p align="center"><img src="images/finishes.jpg" alt="The eight shelf finishes" width="99%"></p>

## Install

1. Open the [latest release](../../releases/latest) and download `Raff-Setup-….exe` (about 115 MB).
2. Run it. Windows may show **"Windows protected your PC"**, because the installer is not signed with a paid certificate. If you downloaded it from this page, choose **More info**, then **Run anyway**.
3. Accept the agreement, choose a folder, and open Raff.

To make sure your download is the original, compare its fingerprint with the SHA-256 written in the release notes:

```powershell
Get-FileHash .\Raff-Setup-0.9.0.exe
```

## Your first book

1. Choose **Add book**, then **Take photos with phone**.
2. Scan the code with your phone. Both devices must be on the same Wi-Fi network.
3. Photograph the front, the spine and the back. Check the edges on the computer.
4. Type the title and choose **Look up** to fill in the author, pages and size.
5. Choose **Add to shelf**.

## Your library on your phone

<p align="center"><img src="images/phone.jpg" alt="Raff on a phone: shelves, books, reading and the options of a book" width="720"></p>

In **Settings › Phone**, turn on access and scan the code. There is nothing to install on the phone. The link works while Raff is open on the computer. If Windows Firewall asks, allow private networks.

## Privacy, and where your books are kept

- Your library is an ordinary folder on your computer: `Documents\Raff Library`. It stays there if you update or remove Raff.
- Raff has no server, no account, no ads and no tracking.
- When you look up a book, its title, author or ISBN is sent to public catalogues: Open Library, Internet Archive, Wikidata and Apple Books, and Google Books if you add your own key. You can turn off automatic lookup.
- When you search for an audiobook, your search words are sent to archive.org. If you add a YouTube recording, it plays from YouTube, under YouTube's own terms.
- Syncing is optional and off at first. It goes through a folder you already share between devices (such as OneDrive or Dropbox) or through your own Google Drive.
- Phone access is optional too. Your library is then served on your own network, only to devices that have your code.
- Raff keeps earlier copies of the library, and can keep a second copy in another folder or drive.

## How it was made

Raff is a desktop program built with [Electron](https://www.electronjs.org) and TypeScript, with the help of artificial intelligence.

- **The shelf** is a real 3D scene drawn with [Three.js](https://threejs.org). Each book is a model built from its own height, width, thickness and photos.
- **The covers** are straightened by finding the four corners in the photo and undoing the camera's perspective, on your computer.
- **The interface** uses [Preact](https://preactjs.com), and was designed for Arabic and English together, so everything mirrors properly: bars, shelves, page direction.
- **The reader** is built on Mozilla's [PDF.js](https://mozilla.github.io/pdf.js/).
- **Syncing** merges changes book by book, so two devices can be edited separately and joined later.

The full list of open-source parts and their licences is in [THIRD-PARTY.txt](THIRD-PARTY.txt).

## Questions

**Is it free?** Yes, for personal, educational and work use.

**Is it open source?** No. This page holds the program and its documentation, not its source code. The installed program is locked, and a modified copy will not start.

**Is there a version for Mac, Linux, Android or iPhone?** Not now. The program runs on Windows, and phones open the library through the browser.

**Which languages does the app speak?** English, Arabic, Spanish and Simplified Chinese. Raff opens in the language of your system when it is one of these, and you can change it in **Settings › Appearance**.

**Something is wrong, or missing?** [Open an issue](../../issues) and say which version you have (**Settings › About**) and what you did before it happened. Please don't attach private photos or files.

## Licence

© 2026 kar1qan. All rights reserved. Free to use under the [end user licence agreement](LICENSE.txt) ([العربية](LICENSE.ar.txt), [Español](LICENSE.es.txt), [简体中文](LICENSE.zh-CN.txt)). You may share the unchanged installer free of charge; you may not modify, sell or reverse engineer Raff, except where the law gives you that right.

Book covers in the pictures belong to their publishers and artists.

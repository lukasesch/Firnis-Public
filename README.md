<p align="center">
  <img src="assets/icon.png" width="120" alt="Firnis app icon">
</p>

<h1 align="center">Firnis</h1>

<p align="center">
  <b>Photo editing and illustration for iPad.</b><br>
  The tools you know from the desktop, rebuilt for Apple Pencil.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/iPadOS-26-black" alt="iPadOS 26">
  <img src="https://img.shields.io/badge/Swift-6-F05138" alt="Swift 6">
  <img src="https://img.shields.io/badge/Rendering-Metal-555" alt="Metal">
  <img src="https://img.shields.io/badge/Status-Closed%20beta-2b7a78" alt="Closed beta">
</p>

<p align="center">
  <img src="assets/workspace.jpg" alt="Firnis workspace with a painting, tools, color wheel and layers panel">
</p>

> **The source code is private.** Firnis is a product in development, so this repository is a showcase.
> For hiring teams I'm happy to walk through the code or grant temporary read access. See [Contact](#contact).

## At a glance

| | |
|---|---|
| **Platform** | iPad, iPadOS 26, Apple Pencil |
| **Language** | Swift 6 with strict concurrency |
| **UI** | SwiftUI and UIKit |
| **Rendering** | Custom Metal engine, no PencilKit |
| **Tests** | ~4,500 tests with Swift Testing |
| **Size** | ~800 Swift files, 12 Metal shader files |
| **Status** | Closed beta with two designers who use it in their daily work |

## Features

**Painting**
- Own brush engine with 120 Hz Apple Pencil input, smudge and a mixer brush that carries wet paint
- Brush Studio to build and tune brushes, import of Photoshop `.abr` and Procreate `.brush` / `.brushset`

**Layers**
- Layers, folders, clipping, layer masks and vector masks, Photoshop-style blend modes
- Layer styles with Blend If, drop shadow, stroke and more

**Editing**
- 17 adjustments such as Levels, Curves, Hue/Saturation and Gradient Map
- Selections with lasso, magic wand and color range, transform with perspective and warp, liquify
- Pen tool with paths, text and shape tools, clone and pattern stamp, dodge, burn and sponge

**Color and files**
- Color management with ICC profiles, Display P3 canvases and CMYK soft proofing
- Own PSD reader and writer, autosave and a versioned package format
- Timelapse recording and export

**Workflow**
- Reference board and a 3D viewer for lighting reference
- Perspective guides, symmetry and full hardware keyboard support

## Engineering highlights

- **Metal instead of PencilKit.** Brushes, layers and blend modes are drawn by a renderer written from scratch. Blend modes run through framebuffer fetch, and large documents are paged in and out of GPU memory.
- **Architecture enforced by the build.** The code is split into layers (Document, Input, Stroke, Rendering, Export, State, Canvas, UI). A build phase script fails the build as soon as a lower layer references a higher one.
- **Built for memory pressure.** Undo history survives memory warnings, and the app tells the user instead of failing silently.
- **Files that stay readable.** Every file records the oldest app version that can open it, and a failed save is reported right away with its reason.
- **Tested.** Around 4,500 tests in 450+ files with Swift Testing cover brushes, blend modes, adjustments, file import and autosave.

## Screenshots

<table>
  <tr>
    <td><img src="assets/gallery.jpg" alt="Gallery"></td>
    <td><img src="assets/adjustments.jpg" alt="Image adjustments menu"></td>
  </tr>
  <tr>
    <td align="center">Gallery</td>
    <td align="center">Image adjustments</td>
  </tr>
  <tr>
    <td><img src="assets/brush-library.jpg" alt="Brush library"></td>
    <td><img src="assets/brush-studio.jpg" alt="Brush Studio"></td>
  </tr>
  <tr>
    <td align="center">Brush library</td>
    <td align="center">Brush Studio</td>
  </tr>
  <tr>
    <td><img src="assets/layer-style.jpg" alt="Layer style dialog"></td>
    <td><img src="assets/curves.jpg" alt="Curves adjustment"></td>
  </tr>
  <tr>
    <td align="center">Layer style</td>
    <td align="center">Curves</td>
  </tr>
  <tr>
    <td><img src="assets/liquify.jpg" alt="Liquify mode"></td>
    <td><img src="assets/perspective-guide.jpg" alt="Perspective guide"></td>
  </tr>
  <tr>
    <td align="center">Liquify</td>
    <td align="center">Perspective guide</td>
  </tr>
</table>

## Contact

Firnis is built by **Lukas Esch**, software developer and former concept artist from Cologne.

- LinkedIn: [lukas-esch-dev](https://www.linkedin.com/in/lukas-esch-dev)
- Instagram: [@firnisapp](https://instagram.com/firnisapp)
- Code walkthrough or TestFlight access: message me on LinkedIn

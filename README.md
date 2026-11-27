# Shinsekai Screenshot OCR

A GNOME Shell extension that adds an OCR mode to the screenshot UI. It sends a selected screen region to Tesseract and copies the recognized text to the clipboard.

## Upstream and attribution

This repository is a maintained fork of [nbubis/gnome-screenshot-ocr](https://github.com/nbubis/gnome-screenshot-ocr), originally authored by Nathaniel Bubis and subsequently improved with contributions from other developers. The upstream MIT licence and copyright notice are retained in [LICENSE](LICENSE). Shinsekai-specific maintenance and changes are developed in this repository.

## Usage

Open the GNOME screenshot UI with the Print Screen key, select the area-selection mode, and choose the OCR (`<>`) button. Recognized text is copied to the clipboard.

The extension preferences let you enable or disable installed Tesseract languages and change their recognition priority.

## Dependencies

Tesseract OCR and the language data you want to use must be installed.

Fedora:

```sh
sudo dnf install tesseract tesseract-langpack-eng tesseract-langpack-nld
```

Debian and Ubuntu:

```sh
sudo apt install tesseract-ocr tesseract-ocr-eng tesseract-ocr-nld
```

## Installation

From the repository root, compile the settings schema and package the extension:

```sh
glib-compile-schemas schemas
gnome-extensions pack --force --out-dir=dist .
```

Then install and enable the generated package:

```sh
gnome-extensions install --force dist/screenshot-ocr@shinsekai.tech.shell-extension.zip
gnome-extensions enable screenshot-ocr@shinsekai.tech
```

# Tesseract at UB Mannheim

The Mannheim University Library (UB Mannheim) uses Tesseract to perform text recognition (OCR = optical character recognition)
for historical German newspapers ([Allgemeine Preußische Staatszeitung](https://de.wikipedia.org/wiki/Allgemeine_Preu%C3%9Fische_Staatszeitung), [Deutscher Reichsanzeiger](https://de.wikipedia.org/wiki/Deutscher_Reichsanzeiger)). The latest results with text from more than 700000 pages are available [online](https://digi.bib.uni-mannheim.de/periodika/en/imperial-gazette/ocr/).

## Tesseract installer for Windows

Normally we run Tesseract on Debian GNU Linux, but there was also the need for
a Windows version. That's why we have built a Tesseract installer for Windows.

**WARNING: Tesseract should be either installed in the directory which is suggested during the installation or in a new directory. The uninstaller removes the whole installation directory. If you installed Tesseract in an existing directory, that directory will be removed with all its subdirectories and files.**

The latest installers can be downloaded here:
* [tesseract-ocr-w64-setup-5.5.3.20260724.exe](https://github.com/tesseract-ocr/tesseract/releases/download/5.5.3/tesseract-ocr-w64-setup-5.5.3.20260724.exe) (64 bit)

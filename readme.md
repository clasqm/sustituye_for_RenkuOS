sustituye
=======================

**Description:** Substitutes a string  by a literal string, and overwrites the original file. Like Search-and-Replace for text files.

This CLI program replaces text chunks, matched using regular expressions, in the given files.

`sustituye --old="(Plinio The Elder)" --new="Plinio The Younger (not \1)"  filename.txt`

Changes all appearances of "Plinio The Elder" to "Plinio The Younger (not Plinio The Elder)".

The file name is "sustituye" (Spanish for "substitute").

Converted from Python 2 to Python 3 and packaged for Haiku by Michel Clasquin-Johnson. Tested on Haiku R1/beta6 x86_64.

**Requires:** Python 3

**Original Source:**  https://matracas.org/utiles/index.html.en

**License:**  GNU GPL v2

(c) 2010 Alberto Gonzalez Palomo


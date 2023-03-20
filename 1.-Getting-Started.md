# Local machine with Node.js

Originally built on Node Version: 18.12.0

1. Download and install node ([https://nodejs.org/en/download/](https://nodejs.org/en/download/))
2. Download and unzip this repository to your local drive
3. Open a CMD terminal
4. Navigate to the ./src directory
5. Type "node rfxGcodePP.js --in [Path to Input File]
  - This will create an output file of the same name with an "rfx-modified" tag added

Options
  - --in:  Required, Path to input file
  - --out: Optional, Path to output file
  - -o:    Optional, Overide to overwrite the input file in place (Useful for PP in Prusa Slicer)

# Using with PrusaSlicer on Windows
1. Download and unzip this repository to your local drive.
2. Navigate to the ./src folder within the unzipped file.
3. Copy the path to rfxGcodePP.bat
4. Within PrusaSlicer, navigate to "Print Settings - Output Options - Post-processing scrits"
5. Paste the path into the Post-processing scripts textbox.
6. Slice and export files normally.  A command line will pop up to convey post processor messages and when complete, can be closed by pressing any key. The exported file is modified in place and is the same name and location as you choose during export.

# Webbrowser Usage
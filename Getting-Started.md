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

# Webbrowser Usage
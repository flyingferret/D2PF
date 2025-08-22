# D2PF
Dotlan to  PathFinder Converter 

Simple Python script for converting SVG map files from dotlan (e.g. https://evemaps.dotlan.net/svg/domain.svg )  into JSON files that can be easily imported into explorer mapping took Path Finder.

# Installation

1. Make sure Python 3 is installed. (https://www.python.org/downloads/)
2. Download the files from this repository and extract them somewhere 
3. Open a terminal and change the active directory to the folder where you extracted the files from this repository (`cd C:\path\to\extracted\files`)
4. Install the required libary by typing `pip install requests` in the terminal

# Usage

1. Download the region map from dotlan to the SVG folder (`wget 'https://evemaps.dotlan.net/svg/domain.svg' -o svg/domain.svg`) replacing `domain` with the region you want to download.
2. Run the application with `python ./D2PF.py`
3. Follow the instructions
4. Wait until the conversion is complete

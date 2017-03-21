# Welcome to the puzzles wiki!

The code in this repo is pre-production.

## Installation Instructions for the Intrepid

Realize that this information will change and that the changes may not be backward compatible. Hopefully that will not matter as it should just be a matter of removing the old modules and if I've got around to it installing the production ones with pip.

This is all Python 3.6.

You need to install the uniseg package which is installer with pip. For the curious it is required to segment Unicode strings by grapheme according to Unicode Annex 29. Just do

`pip install uniseg`

You will then need text-fabric and text-fabric data installer via pip

`pip install text-fabric`
`pip install text-fabric-data`

Following this you will also need the sblgnt TF data file with any trailing punctuations stripped which was provided by Eliran Wong. This is provided in the add-ons-TF.zip file available at https://github.com/47rooks/bible-software-modules/blob/master/TF-Data/Unicode_no_punctuations.tf. Take the Unicode_no_punctuations.tf and install it in the text-fabric-data\greek\sblgnt directory.

wordsearch.py, in the puzzles.wordsearch package relies upon the puzzles.core package, available in this repo, and the bibleutils package available https://github.com/47rooks/bible-utilities/tree/master/bibleutils. This only amounts in the end to three .py files.

1. from puzzles.wordsearch wordsearch.py
2. from puzzles.core etcbc.py
3. from bibleutils versification.py

The simplest way to get all these is to clone the two repos, puzzles and bible-utilities.

Now these need to be made available to the the Jupyter notebook. The simplest way I know to do that is to set PYTHONPATH to the top level package directories, and then boot the notebook server with the environment set. On Windows I did it this way 

`PYTHONPATH=C:\Users\<USER>\github\bible-utilities;C:\Users\<USER>\github\puzzles`
`jupyter notebook`

Next you need to get the Jupyter notebook which is in yet another repo bible-software-modules at https://github.com/47rooks/bible-software-modules, in the TF-Notebooks folder. Put this file wherever you have your notebooks and find it in the Jupyter browser and open it.

At this point the notebook should be self-explanatory.
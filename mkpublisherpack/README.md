# mkpublisherpack

Build a sheet music score publication pack that can be submitted to sheet music resellers.

It uses the PDF-exported output of any of a number of music notation editors (MuseScore, Finale, Sibelius, Dorica, et al) and combines all the instrument parts into a single PDF file and bookmarks each part for easy access. It also generates a cover page, as one would find on professionally-published music arangements/compositions.

# Synopsys

Export all the parts from your music notation software that you wish to include in the publications as separate PDF files, as shown below.
Note that the index and bookmarks are generated based on the name of the files, therefore the file naming conventions is important:

1. [Composition Name] - [Instrument Name].pdf
2. The shortest file name is the conductor score in the form [Composition Name].pdf. It will also be listed as the first item in the index.

		$ ls *.pdf
		'Our House - Big Band.pdf'
		'Our House - Big Band - Alto Saxophone 1.pdf'
		'Our House - Big Band - Alto Saxophone 2.pdf'
		'Our House - Big Band - Alto Saxophone 3.pdf'
		'Our House - Big Band - Baritone Saxophone.pdf'
		'Our House - Big Band - Bass Guitar.pdf'
		'Our House - Big Band - Bass Trombone.pdf'
		etc...


The publisher pack shows this list on the conver page:

![Coverpage](.images/coverpage.png)

All instrument parts are bookmarked, which allows quick navigation between parts:

![Bookmarks](.images/bookmarks.png)

# Prerequisites:

You need to have the PDF Toolkit installed, a.k.a. "pdftk", as well as "pandoc". Install these using your particular software installation method.

# Usage:

Run this command from within the directory of the PDF files. There are no command-line parameters.

    mkpublisherpack.sh

The name of the publisher pack is based on the shortest PDF filename in the directory, which is also assumed to be the conductor score.
You would end up with a file called something like this:

    [Composition Name] - Publisher Pack.pdf

Upload this to your chosen sheet music reseller.
I use https://www.arrangeme.com, who then also re-publish on https://sheetmusicplus.com

# Installation:

Copy these files into your /usr/local/bin directory

    $ chmod +x mkpublisherpack.sh
    $ sudo cp mkpublisherpack.sh /usr/local/bin

# Configuration

Edit the file .attribution. If the file does not exist, it will automatically be created.
The content of this file will appear on the cover page. Example:

		$ cat .attribution
		Arranged for Big Band: Gerrit Hoekstra

		Composers: Cathal Smyth, Chris Foreman
		Original Artists: Madness


# Author:

Gerrit Hoekstra. You can contact me via https://github.com/bignosethethird

# Environmental Notice:

This work was created from 100%-recycled electrons. No animals were hurt during the production of this work, except when I forgot to feed my cats that one time. The cats and I are on speaking terms again.

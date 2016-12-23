## Requirements

To download and use Michelangelo, you'll need a few free tools:

* Git

* Bash shell

* **pdflatex**

* **bibtex**

* **Italian (or any non-English language) extensions for Latex's Babel** (optional)

* **pdftk**



## Retrieving Michelangelo

Michelangelo is hosted on GitHub - to download it, just run:

> git clone https://github.com/giancosta86/Michelangelo.git

If you wish, you might choose to fork it, then clone your own copy.


## Very first creation of the PDF document

This is recommended in order to ensure you have all the required tools before starting your customization:

1. Open Bash within Michelangelo's *project directory*

1. If **build.sh** is not executable, run **chmod u+x build.sh**

1. Run **./build.sh**

If everything is ok, in the **build** subdirectory (which is *not* versioned by Git) you'll find **Document.pdf**.

From now on, running **./build.sh** will create the updated PDF document - or, at least, will show errors.


## First customization

You should open the **Document.tex** file and:

1. Customize the header at the beginning

1. Edit the line **\\usepackage[italian,english]{babel}** by deleting one of the 2 languages - if you use one only

1. Edit the **\\title{...}** and **\\author{...}** commands

1. Delete one of the two abstracts, or change them according to the languages of your document


You should also replace the **cover.pdf** file in the project's directory with your own cover.


## Setting up the chapters

* In **Document.tex**, you should edit the existing **\\chapter{...}** commands - and rename the files in the **\\input{...}** commands; consequently, the related **.md** files in the **markdown** subdirectory should be equally renamed.

* You should add more chapters using the same pattern - in addition to creating Markdown files in the **markdown** subdirectory


## Images

Images should be stored under the **images** subdirectory; they can later be referenced via the standard Markdown syntax for images, using the relative path **images/...**.



## Bibliography

An example bibliography is provided in **biblio.bib** - don't forget to replace it with your own! :)


## Further settings

You can change anything within **Document.tex** - it's a standard \LaTeX file! Should you need even more flexibility, please remember that you can also edit **build.sh** - for example, to add some preprocessing.

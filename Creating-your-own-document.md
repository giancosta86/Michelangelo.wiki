Michelangelo is *a Docker image*, providing all the tools required to create *a hybrid Markdown-LaTeX book* - or any other document - in a self-contained environment.


## Requirements

* a UNIX system with **Docker** installed and running. Please refer to [Docker's documentation](https://docs.docker.com/engine/installation/). In particular, Michelangelo has been tested on Xubuntu

* a current user that:

    * belongs to the **docker** group, so as to use Docker without running *sudo*

    * has **UserId = 1000** and **GroupId = 1000** - that should be the default in Ubuntu


## Setup guide

First of all, you need to install the main script:

1. Download the **michelangelo** script from [the project's latest release](https://github.com/giancosta86/Michelangelo/releases/latest) 

1. Put it into any directory in your PATH

1. Ensure that it is executable; if not, please open a shell in its directory and run:

    > chmod u+x michelangelo

That is all. Now, let's try creating our first document.


## Creating a document

1. Open a shell and **cd** to the directory *where the book's root directory should be located*

1. Run: 
    
    > michelangelo
    
    The script will create a **doc** directory and Docker will automatically download the required files - just the first time

1. In the end, your shell prompt will be replaced by a different one - as you are now in a separated container dedicated to the current book (whereas your operating system is named *the host system*). 
In particular, the **/doc** directory in the container *is always synchronized with the* **doc** *directory created in the current directory of the host system* 

1. Let's create a copy of the sample book provided by the container:

    > docInit

1. Now, to ensure that everything is ok, run:

    > docBuild

    This command is paramount, as you'll have to run it whenever you change the book.

1. The build process should be successful; to inspect the compiled document, you can open the **doc/build** directory in the host system and open **Document.pdf**

1. Now, you can edit the files in the **doc** directory:

    * in the *host system* - usually via visual editors

    * in the container itself - which provides **nano** with *syntax highlighting*

1. Whenever you want to check the result of your editing, just run **docBuild** *within the container* and open/refresh the PDF document in your preferred viewer

1. To exit the container, run **exit**


Of course, you can edit the files even when the container is no more running; however, to compile them and create the up-to-date PDF file:

1. Run **michelangelo** again, within the current directory (the one containing **doc**)

1. Run **docBuild** *in the container* as much as required

1. Exit the container in the end (via **exit**)


## Customizing the sample book


### First steps

You should open the **Document.tex** file and:

1. Customize the header comments at the beginning

1. Edit the **\\title{...}** and **\\author{...}** commands

1. Delete one of the two abstracts, or change them according to the languages of your document


You should also replace the **cover.pdf** file in the project's directory with your own cover; if your document does not require a cover, you should delete that file.


### Setting up the chapters

* In **Document.tex**, you should edit the existing **\\chapter{...}** commands - and rename the files in the **\\input{...}** commands; consequently, the related **.md** files in the **markdown** subdirectory should be equally renamed.

* You should add more chapters using the same pattern - in addition to creating the related Markdown files in the **markdown** subdirectory


### Images

Images should be stored under the **images** subdirectory; they can later be referenced via the standard Markdown syntax for images, using the relative path **images/...**.


### Bibliography

An example bibliography is provided in **biblio.bib** - don't forget to replace it with your own! :)


### Further settings

You can change anything within **Document.tex** - it's a standard LaTeX file!


## Further references

Michelangelo is just a Docker image - and its **michelangelo** script just creates a container in a smart way - which can be customized in many ways. To know more about Docker, please consult:

* My [Introduction to Docker](http://www.slideshare.net/giancosta86/introduction-to-docker-43302266) on SlideShare

* [Docker's documentation](https://docs.docker.com/)
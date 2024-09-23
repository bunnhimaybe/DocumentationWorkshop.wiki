# Sphinx 
A documentation generator tool that can translate plain text source files into various output formats, produce cross-references, indices, etc. If a directory contains reStructeredText or Markdown documents, Sphinx can generate a series of HTML files, PDF files, pages, and more since the tool focuses on documentation, it can be used to generate blogs, homepages, and books.

### Overview
* Supports Python, C, C++, Javascript, and reStructedText
* Allows for various type of documentation such as webpages, printable PDF, documents for e-readers (ePub)
* Allows the use of reStructuredText and Markdowns
* Extensive system of cross-referencing and code documentation ability to syntax highlights for code samples
* Allows for first and third party extensions
* Uses ``docstrings``
* Allows users to describe various addition and changes for Documentation
* Allows users to list out various paramaters and methods of the code to provide comment and information of what each function does in the source code

## Installation
### How to Install Sphinx
Python must be installed. The recommended download is Python 3+ but Python 2.7 is fine. 
In Windows, make sure the 'pip' and 'PATH' boxes during download installation is checked.

To check if python downloaded correctly, run the following commands based on the operating system (OS) used in your command or terminal line.
* Windows:
    * ``$ py --version``
* MacOS:
    * ``$ python3``

To install Sphinx, run the following commands:
* Windows:
    * ``$ pip install -U sphinx``
* Linux:
    * ``$ apt-get install python3-sphinx``
* MacOS:
    * ``$ brew install sphinx-doc``
### Environment Setup
* Create a folder in a directory
    * Pathway: C Drive > Users > [YourFolder] > [CreateFolder]
* Open [CreateFolder]in Visual Code Studio
* Create a new file and name it README.rst 
* Open command line and change directory to the [CreateFolder] pathway and type the following:
    * ``python -m venv .venv``
* Change directory to the [CreateFolder] > [.venv] pathway and type the following:
    * ``sphinx-quickstart docs``
* Separate source and build directory, choose 'yes'
* Insert project name, author, release, and language information
* Make HTML document using the following command:
    * ``make html``
* Add additional ``doctree`` by creating new file.rst and place the file name ``index.rst`` file under ``toctree``

    * config.py: includes imports, extensions, project information, 
    * index.rst: main root page of the documentation
    * usage.rst: second page of the documentation 
    * customisation.rst: third page of the documentation

### Further Information
* README.rst: information about the folder and files
    * .venv: supports the creation of a virtual environment, allows developers to control software dependendies such as packages and libraries
        * docs: location of your build and source directory folders
            * build
                * doctrees: shows the specific content in each doctrees
            * html
                * creation of webpages
                * index is your main root file, click this documentation to see the entire information 
                    * The Sphinx Documentation is found in this file

* index.rst: main page
    * Header: Sphinx Documentation
    * subHeader(s): Overview, Definition, Navigation 
* usage.rst: second content page
    * Header: Installaton and Environment
    * subHeader(s): How to Install Sphinx, How to Set-Up Environment
* customisation.rst: third content page
    * Header: Customisation
    * subHeader: restructuredText and Markdowns, Paragraph Markups, Objects, See also and Change

## Resources
[Sphinx GitHub](https://github.com/sphinx-doc/sphinx/tree/master) <br>
[Read the Docs](https://about.readthedocs.com/)
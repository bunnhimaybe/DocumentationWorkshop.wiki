# Sphinx 
A documentation generator tool that can translate plain text source files into various output formats, produce cross-references, indices, etc. If a directory contains reStructeredText or Markdown documents, Sphinx can generate a series of HTML files, PDF files, pages, and more since the tool focuses on documentation, it can be used to generate blogs, homepages, and books.

### Overview
* supports Python, C, C++, Javascript, and reStructedText
* allows for various type of documentation such as
* webpages
* printable PDF
* documents for e-readers (ePub)
* allows the use of reStructuredText and Markdowns
* extensive system of cross-referencing and code documentation
* ability to syntax highlights for code samples
* allows for first and third party extensions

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

## Resources
[Sphinx GitHub](https://github.com/sphinx-doc/sphinx/tree/master)
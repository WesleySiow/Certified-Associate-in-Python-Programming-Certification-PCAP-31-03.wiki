Welcome to the Certified-Associate-in-Python-Programming-Certification-PCAP-31-03 wiki!


Creating a Python Package
Introduction
Modules are the main way we share code in Python, but modules are almost always shared as a part of a package. In this hands-on lab, we'll create an installable package that contains a module and exposes some functions directly through the package itself. To feel comfortable completing this lab, you'll want to know how to create and use packages (watch the "Creating and Using Packages" video from the Certified Associate in Python Programming Certification course), as well as how to make an installable package and install packages (watch the "Distributing and Installing Packages" video from the Certified Associate in Python Programming Certification course).

Solution
To work through the lab, you can either log in via a terminal on your local machine and use a text editor in the terminal, or you can use VS Code in the browser. This lab guide will go through the steps using VS Code in the browser.

Logging In
Using the Terminal To Complete the Lab
There are a couple of ways to get in and work with the code. One is to use the credentials provided in the lab, log in with SSH, and use a text editor in the terminal, such as Vim.

Note: When copying and pasting code into Vim from the lab guide, first enter :set paste (and then i to enter insert mode) to avoid adding unnecessary spaces and hashes. To save and quit the file, press Escape followed by :wq. To exit the file without saving, press Escape followed by :q!.

Using VS Code To Complete the Lab
You can also access the lab using VS Code in the browser. If you'd like to go this route, then follow the steps below:

Navigate to the public IP address of the workstation server (provided in your lab credentials) on port 8080, using http (e.g., http://PUBLIC_IP:8080).
If you receive a notification indicating the connection is not secure, click Advanced. Then, proceed to the server.
Use the password provided in your lab credentials.
Create the Folder Structure for the words Package within the ~/packages Directory
If using VS Code, in the menu at the top, click Terminal > New Terminal.

In the terminal, set your Python environment for this lab:

pyenv global 3.7.7
In the terminal section, create the ~/packages/words/src/ directory:

mkdir -p ~/packages/words/src/words
Move the ~/generator.py file to the newly created directory:

mv ~/generator.py ~/packages/words/src/words/
Create the setup.py file:

touch ~/packages/words/setup.py
Create the __init__.py file:

touch ~/packages/words/src/words/__init__.py
Write the random_word and random_words Functions within the words.generator Module
Click Open Folder.

Open the ~/packages/words/ folder.

Click to expand src.

Click to open the generator.py file.

Add the following lines to the bottom:

def random_word():
    return random_words(1)[0]

def random_words(length):
    return sample(WORD_LIST, length)
Customize ~/packages/words/src/words/__init__.py to Provide the random_words Function
Click to open the ~/packages/words/src/words/\_\_init\_\_.py file.

Add the following to the file:

__all__ = ["random_words"]

from .generator import *
Write the setup.py, Build a Wheel, and Install the Package Using pip
Click to open the ~/packages/words/setup.py file.

Add the following to the file:

from setuptools import find_packages, setup

setup(
    name="words",
    version="1.0.0",
    description="Helper library for working with random words",
    package_dir={"": "src"},
    packages=find_packages(where="src"),
)
In the terminal section, if you aren't already in the ~/packages/words directory, change to it:

cd ~/packages/words
Install wheel:

pip install --user --upgrade wheel
Build a wheel for our package:

python setup.py bdist_wheel
Install our package using pip:

pip install --user ~/packages/words/dist/words-1.0.0-py3-none-any.whl
Change to the root directory:

cd ~
Run the ~/using_packages.py script:

python using_packages.py
You should then see a list of random words.

Conclusion
Congratulations on successfully completing this hands-on lab!
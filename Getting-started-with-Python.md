This tutorial helps beginners set up a coding environment on their computer. It walks through the essential steps in a simple, beginner-friendly way. Feel free to update this setup as you learn new tricks, discover better tools/resources, or refine your workflow. 

# Set up your coding environment

## Installing a code editor

To write code and organize it efficiently, you'll need to use a code editor. The option we recommend here is [VS Code](https://code.visualstudio.com/download).

Unlike MATLAB or R, which are both programming environments that include their own built-in editor, console, and libraries, a code editor like VS Code is a **general-purpose tool**: it doesn’t come with a programming language or environment by default. Instead, it lets you work with many languages (including Python, R, C++, etc.) giving you more flexibility and control over your workflow and environment setup.

## Installing Python

To start using Python, you need two things: the Python interpreter (which runs your code) and a package manager (which installs and manages external libraries).

Fortunately, you don’t need to install them separately, both of the tools below automatically include a full Python installation and their own package management system:

* [Astral UV](https://docs.astral.sh/uv/) - a fast, modern Python package and environment manager.
* [Conda](https://www.anaconda.com/docs/getting-started/miniconda/install) - well suited for machine learning and GPU libraries.

Berk Gercek wrote a more detailed [[guide on choosing the right package manager|Tips-and-Tricks-for-coding-in-Python]] and as he recommends, **we’ll go with `uv` here**.

Check that `uv` is correctly installed by typing `uv --version` in your terminal. If the library is not found, you might want to restart your computer. 

## Creating virtual environments 

Once `uv` is correctly installed, we will need to create a virtual environment. A virtual environment is an isolated workspace that keeps the Python libraries of one project separate from others. This prevents version conflicts and makes your setup easier to reproduce.
We recommend creating one virtual environment per project, so that each project (contained within its own main folder or repository) has its own independent Python setup.

* Step 1: create a new project folder (e.g., `my_project` in `Documents/`).
* Step 2: open a new terminal in VS Code, and move inside this folder using the `cd` command 
```
cd Documents/my_project
```
* Step 3: create a new environment.
```
uv venv --python 3.10 # choose the python version 
```
It will create a hidden folder called `.venv/` inside the repository, inside which all libraries will be installed. 
* Step 4: activate the environment.
```
source .venv/bin/activate # on MacOS or Linux
./.venv/Scripts/activate.bat # on Windows
```
If it worked, you should see the name of the repository in parenthesis:

<img width="432" height="45" alt="Screenshot 2025-10-20 at 14 08 56" src="https://github.com/user-attachments/assets/1dc3a249-deff-4798-99f8-d943f62d2c0b" />

* Step 5: install libraries.
Here I'll recommend that you start with `pandas` `numpy` and `matplotlib`.
```
uv pip install pandas
```
You can install several libraries at once by listing them in the same command:
```
uv pip install pandas numpy matplotlib
```

## Running your first Python file. 

In VS Code, open the Extensions panel on the left, search for “Python,” and install the official extension by Microsoft.
Then restart VS Code to activate it.

Go to **File** -> **Open folder** and select your repository (the folder where you created your virtual environment).
Create a new file with Cmd + N (MacOS) or Ctrl + N (Windows/Linux), then save it as `test.py` in your project folder.

Write a simple test script
```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

print("Import worked successfully!")
```

You can run the script in two ways:
* From the terminal
Make sure your environment is activated:
```
source .venv/bin/activate    # on Linux/Mac
.\.venv\Scripts\activate.bat # on Windows
```
Then execute:
```
python test.py
```
* From the VS Code interface
Click the **Run** button on the top-right corner. Make sure the correct Python interpreter (your virtual environment) is selected, you can check or change it from the bottom-right corner of the VS Code window. It is possible that VS Code won't automatically find the interpreter  (`.venv/bin/python` folder).  In this case, click the bottom-right corner "Select Interpreter" button -> Enter interpreter path -> Find... and select `.venv/bin/python` folder (TIP, if you don't see it because it is hidden, you can press `Cmd` + `Shift` + `.` on MacOS to reveal it). 

If you see `Imports worked successfully!` in the terminal output, your basic Python setup is complete.

## Work with Jupyter Notebooks
1. **Install extensions**  
   From the VS Code Marketplace, install the **Python** and **Jupyter** extensions.

2. **Create a notebook**  
   Create a new file and save it with the `.ipynb` extension.

3. **Install a kernel for your environment**  
   In each Python environment you want to use with VS Code, install `ipykernel`:

```
uv pip install ipykernel 
```
4. **Select the kernel**  
In the notebook, choose **Select Kernel** and pick the environment associated with your project.

# Resources

## Interactive courses

* https://exercism.org/tracks/python (fully free)
* https://www.codecademy.com/learn/learn-python (some courses are free, full track requires payment)
* https://app.datacamp.com/ (some courses are free, full track requires payment)

## Youtube videos channels
You should set up a coding environment on your computer first (see above). 

* FreeCodeCamp
https://www.youtube.com/watch?v=nLRL_NcnK-4&t=28178s

## Books

Python Crash Course, by Eric Matthes
* https://drive.google.com/file/d/1Hu_Rd-spILyNWmoBw1HubHWrkmfz0zKh/view


## Most important libraries for data science

| [NumPy](https://numpy.org/) <br> Numeric | [SciPy](https://scipy.org/) <br> Signal processing | [Matplotlib](https://matplotlib.org/) <br> Plotting | [Pandas](https://pandas.pydata.org/)  <br> Tables | [Scikit-learn](https://scikit-learn.org/stable/) <br> Machine learning | [Pathlib](https://docs.python.org/3/library/pathlib.html) <br> File system |
|:-------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------:|:-----------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------------------:|

### Neuroimaging libraries

| [**PsychoPy**](https://www.psychopy.org/) <br> Experiment builder & stimuli | [**MNE-Python**](https://mne.tools/stable/index.html) <br> M/EEG, iEEG, fNIRS analysis | [**fMRIPrep**](https://fmriprep.org/en/stable/) <br> fMRI preprocessing | [**NiLearn**](https://nilearn.github.io/stable/) <br> fMRI analysis & decoding |
|:---------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------------------:|


# Setting up a coding agent in VScode

Students have access to GitHub Pro for free. You can use a LLM agent inside VS Code. 

# Next steps: working on the lab machines

Once Python runs on your laptop, see [[SSH, mosh and screen|SSH-mosh-and-screen]] to log into the lab workstation and the clusters, [[Editing files remotely|Editing-files-remotely]] to run your code there (git + uv), and [[Cluster usage: running many jobs and billing|Cluster-usage-jobs-and-billing]] for larger analyses.

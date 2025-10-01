Work in progress
# Resources

## Interactive courses

* https://exercism.org/tracks/python (fully free)
* https://www.codecademy.com/learn/learn-python (free)
* https://app.datacamp.com/ 

## Youtube videos channels
You should set up a coding environment on your computer first (see next section). 

* FreeCodeCamp
https://www.youtube.com/watch?v=nLRL_NcnK-4&t=28178s

## Books

Python Crash Course, by Eric Matthes
* https://drive.google.com/file/d/1Hu_Rd-spILyNWmoBw1HubHWrkmfz0zKh/view


## Most important libraries for data science

| [![NumPy](https://raw.githubusercontent.com/numpy/numpy/main/branding/logo/primary/numpylogo.png)](https://numpy.org/) | [![SciPy](https://scipy.org/images/logo.svg)](https://scipy.org/) | [![Matplotlib](https://matplotlib.org/_static/logo_light.svg)](https://matplotlib.org/) |
|:-------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------:|:-----------------------------------------------------------------------------------:|
| **NumPy** <br> Arrays & math | **SciPy** <br> Scientific computing | **Matplotlib** <br> Plotting |

| [![Pandas](https://pandas.pydata.org/static/img/pandas_secondary_white.svg)](https://pandas.pydata.org/) | [![Scikit-learn](https://scikit-learn.org/stable/_static/scikit-learn-logo-small.png)](https://scikit-learn.org/stable/) | [![OS](https://img.icons8.com/ios-filled/100/000000/console.png)](https://docs.python.org/3/library/os.html) | [![Pathlib](https://img.icons8.com/ios-filled/100/000000/folder-invoices.png)](https://docs.python.org/3/library/pathlib.html) |
|:-------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------------------:|
| **Pandas** <br> Data analysis | **Scikit-learn** <br> Machine learning | **os** <br> System utilities | **pathlib** <br> Object-oriented filesystem |

### Neuroimaging libraries

| [![PsychoPy](https://psychopy.org/_static/psychopy_logotext.png)](https://www.psychopy.org/) | [![MNE-Python](https://mne.tools/stable/_static/mne_logo.svg)](https://mne.tools/stable/index.html) |
|:---------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------:|
| **PsychoPy** <br> Experiment builder & stimuli | **MNE-Python** <br> M/EEG, iEEG, fNIRS analysis |

| [![fMRIPrep](https://fmriprep.org/en/stable/_static/logo.png)](https://fmriprep.org/en/stable/) | [![NiLearn](https://nilearn.github.io/stable/_static/nilearn-logo.png)](https://nilearn.github.io/stable/) |
|:------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------:|
| **fMRIPrep** <br> fMRI preprocessing | **NiLearn** <br> fMRI analysis & decoding |

# Set up your coding environment
## Code editor

Install VS Code. 
https://code.visualstudio.com/download

## Installing python

### Installation

Install python and package manager (conda **or** uv). Installing any of these two includes automatically the installation of python. 

* https://www.anaconda.com/docs/getting-started/miniconda/install
* https://docs.astral.sh/uv/

### Creating virtual environments 

Go inside your repository, then run:
```
uv venv --python 3.10 # choose the python version 
```
If you are on Linux/MacOS, activate the environment with:
```
source .venv/bin/activate 
```
If you are on Windows:
```
./.venv/Scripts/activate.bat 
```

### Installing libraries
```
uv pip install pandas
```

## Work with Jupyter Notebooks

1. Install Extensions: Install the Python extension and Jupyter extension from the VS Code marketplace.
2. Open or Create Projects: Create a new file and rename it with the .ipynb extension. 
3. Make sure to install ipykernel in each environment you want to use with VS code with

```
uv pip install ipykernel 
```

## Setting up a coding agent in VScode

Students have access to GitHub Pro for free. You can use a LLM agent inside VS Code. 
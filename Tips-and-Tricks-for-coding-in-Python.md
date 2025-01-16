Here I'll discuss some nice tools and features that can make coding better/easier for projects. These are mostly small tools and skills that will help you write code faster and spend less time on boilerplate.

## Managing code environments for your project

Keeping a separate environment for your project code and the associated dependencies is very important! That way you don't have conflicts when you change versions of a package for one project and end up breaking code in another. Two major ways of managing environments exist in Python: `venv` and `conda`. Both have their upsides and downsides, but if you need a quick answer *`venv` is better if you don't use GPU libraries like Pytorch that require CUDA, and `conda` is better for any machine learning work*. 

- `venv` is the Python-native virtual environment manager. It creates new environments directly in a folder you specify using `venv ./my_virtual_env` with several options such as the `-p` flag that allows you to specify a python version, e.g. `venv ./.venv -p 3.10`. It can be called with `python3 -m venv` on many platforms, but *I strongly recommend you use [Astral's UV](https://docs.astral.sh/uv/getting-started/installation/) which is a faster and better version. This version is simply called as `uv venv`.

    - Activating an environment made this way requires you to run `source ./virtual_env_folder/bin/activate` on Linux/Mac and `./virtual_env_folder/Scripts/activate.bat` on Windows. Once you run this command, running `python` will put you into a python interpreter using the packages in this environment.

    - Packages in this virtual environment can be installed with `pip` once activated, or `uv pip` if you are using the UV package (`pip` won't work immediately if the environment was created with `uv venv`.

    - `pip`, especially `uv pip`, is extremely fast to install packages compared to `conda`. It only takes a few seconds to install what `conda` would take minutes to do.

- `conda` is the command for Anaconda Python, a system for package management that supplements Python's native `pip`. *Not all packages are available via `conda install`!* Some packages, especially smaller ones made by solo devs, will still require you to use `pip`, which comes in a conda environment.

    - Conda has "channels" which are independent package repositories that can each have different versions of the same package. There is a "default" channel which is maintained by Continuum analytics that has a large number of the standard packages like numpy, scipy, scikit-learn. The `conda-forge` channel is community-maintained and can be uploaded to by anyone. It has a much broader selection comparatively. Other companies maintain their own channels like the Nvidia and Pytorch channels for GPU-related tasks.

    - If you are performing ML `conda` is a good choice because non-python tools required to run ML packages (namely CUDA toolkit) can be downloaded and installed through conda. Separate versions of CUDA can be used for different environments, thought at a huge storage cost of many GB, allowing for deep version control.

    - Conda can be installed via the Continuum.io installer, but *I strongly recommend using Miniforge conda*, which is a smaller version that *automatically uses conda-forge as the main channel*. It's a good open-source solution an can be faster to resolve dependencies.

Conda has amazing features for managing deep learning CUDA installations, but it can be very slow and bloated. I only recommend its use if you plan on using Tensorflow, Pytorch, and similar ML libraries that require Nvidia GPU support.

## Faster, better `pip` and `venv`: Astral UV

If you use the virtual environment system and `pip` to manage your environment, [`uv` is an amazing drop-in replacement for both functionalities](https://docs.astral.sh/uv/getting-started/installation/) that also gives you some bonus features. Where you would normally call `python3 -m venv [my arguments here]` you can use `uv venv` instead, and likewise `uv pip install [ARGS]`. 

UV is written in a low-level systems language called Rust and is generally multiple times faster than the native python equivalents. It also gives you [support for creating and managing projects](https://docs.astral.sh/uv/guides/projects) including initializing a repository structure with a `pyproject.toml` file to specify dependencies, and adding/removing project dependencies via `uv add` and `uv remove`, plus dependency trees with `uv tree`.

## VS Code is more powerful than you think: The debugger and refactoring

I will discuss VS code specifically here, but all of these features are available in most Python Interactive Development Environments (IDEs) such as PyCharm and Spyder. I just don't know those tools so you'll have to figure it out for yourself how to do this.

### Refactoring code using the editor

A common task in coding is to take some code you've already written and turn it into a function so you can re-use it later. VS code's "refactor" tools make this very easy. You just need to highlight a section of code, and if VS code will try to extract it into a function if you choose "extract method":

https://github.com/user-attachments/assets/febebb2a-578f-4dbf-a9ee-4785869e3972

This works for many situations like for loops and a few lines of code, and makes re-using already written code simple!

Additionally, the refactor menu also gives powerful options for moving functions or variables to new files while automatically updating references in your project to that symbol everywhere they occur. Right-clicking on a variable, function, class or other object will give you an option to "rename symbol" and automatically handle changing references:


https://github.com/user-attachments/assets/f695faf3-3568-41b8-88bf-cecf4ae1d7d0

There are also options to move a function/class to a different or new file under the "refactor" option that you can explore.

### Debugging using the integrated debugger

Debugging code is painful. Most people in our field use an interactive terminal to debug, but the python debugger is an incredibly powerful tool that can make finding the source of problems easier. In `ipython` you can run the debugger after an error occurs using `%debug` or with a specific break point where the code will stop using `%debug /path/to/code.py:85 codefunction()` which will stop execution at line 85 if it is called in `codefunction` and let you inspect the state of the process.

VS code lets you do this with a GUI using the debugger tab. When you have an open python file you can run the code using this tab on the left, and it will by default freeze the code on errors and show you a tab with all the variables where it broke. By clicking to the left of the line number in a file a breakpoint will be set at that line, and the debugger will also stop there if it reaches that code:

![image](https://github.com/user-attachments/assets/73ae67f2-03f1-40d5-83ff-d3233953af45)

You can see above that the breakpoint was set at `group = "even" ...` and so the debugger is now at that line, before it has been run, and shows all of the variables at this level of the code for you to inspect.

A toolbar at the top of the editor has several buttons which allow you to continue execution, execute this line, or step into the line. Stepping into the line will execute the line and if any functions/methods/classes are called will go to the first line of that code and show you what is going on there. Play around with your own code to get an idea! You can step back out using the up arrow and restart the script with the green circle arrow.

Additionally, the "debug console" tab at the bottom of the page gives you an interactive console that lets you run code at that scope to inspect variables, run functions, and even plot stuff. 

You can choose what causes the debugger to trigger, what breakpoints you have set, and the current call stack on the bottom of the left pane as well. 

**An amazing feature is that if you right-click on a breakpoint's red dot, you can set a condition for that breakpoint!**. If you only want to stop there if a variable is a certain value, you can use any valid python expression that produces a boolean to condition the breakpoint.

## Packaging python code

I will add more on this later, but structuring your python code into a "package" which can be imported in the interpreter is extremely useful. It allows you to import your code from anywhere and specify dependencies like MNE, numpy and the like, and makes installing your code to run on new computers a breeze. For a good guide on the basics, you can [read the guide for UV, which has many tools to make packaging code easier, here](https://docs.astral.sh/uv/concepts/projects/)


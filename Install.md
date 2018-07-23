Due to the framework's nature as an wrapper for Malmo, a few steps must be taken in order to be able to boot up and run Marlo.

## 1. Install a suitable version of Malmo

# A) Malmo repack

    * This can easily be done by following the step-by-step guide that Malmo provides for [Windows](https://github.com/Microsoft/malmo/blob/master/doc/install_windows.md), [Linux](https://github.com/Microsoft/malmo/blob/master/doc/install_linux.md), [MacOSX](https://github.com/Microsoft/malmo/blob/master/doc/install_macosx.md).
    * Please make sure to download a pre-compiled version of Malmo as posted on the release page as doing this is ***not*** the same as downloading the GitHub repository ZIP file. If you choose to download the repository, you will have to ***build the package yourself*** which is a lengthier process. If you get errors along the lines of "ImportError: No module named MalmoPython" it will probably be because you have made this mistake.*
    * Please ensure that all the redistributables that Malmo requires are installed correctly, and that the following entries appear as environment variables:
        * MALMO_XSD_PATH = Malmo_dir\Schemas folder
        * JAVA_HOME = jdk installation folder

# B) Via Anaconda
Assuming you have [Anaconda](https://www.anaconda.com/download) installed :

### Env Setup
```bash
conda create python=3.6 --name malmo
# you are free to replace '3.6' with python '3.5' or python '2.7'.
# Though only python 3.* versions will be officially supported.
source activate malmo
conda config --add channels conda-forge
```

### Install malmo
```python
conda install -c crowdai malmo
conda install gcc psutil
pip install pygame
```
### Check if Malmo is installed properly
```python
python -c "import MalmoPython" #for use of the Python API
malmo-server -port 10000 # For launching the minecraft client (TODO: Fix name conventions)
# Or if you are not using the conda package, then you are free to launch the minecraft client
# using your method of choice.

# This might take a few seconds on the first execution. So hang in there.
```




2. Clone Marlo repository from [this](https://github.com/spMohanty/marLo/tree/dev) GitHub repository's Master branch.
3. Navigate to the folder where you have downloaded the repository and run the setup.py file: *python setup.py install*
    * This should install all the required packages for Marlo to function.
    * In some special circumstances, some packages might fail to install, prompting you to install them yourself. When this happens, the error message usually contains the name and link to the missing packages which you should install using PyPi.
    * Note: if an import error describing a missing "scoretable" class appears, please downgrade Gym to version 0.7.4 like such: *pip install -U gym==0.7.4*

### Marlo installation with Malmo as PyPi wheel
Assuming you have [Anaconda](https://www.anaconda.com/download) installed :
### Env Setup
```bash
conda create python=3.6 --name malmo
# you are free to replace '3.6' with python '3.5' or python '2.7'.
# Though only python 3.* versions will be officially supported.
source activate malmo
conda config --add channels conda-forge
```

### Install malmo
```python
conda install -c crowdai malmo
conda install gcc psutil
pip install pygame
```
### Check if Malmo is installed properly
```python
python -c "import MalmoPython" #for use of the Python API
malmo-server -port 10000 # For launching the minecraft client (TODO: Fix name conventions)
# Or if you are not using the conda package, then you are free to launch the minecraft client
# using your method of choice.

# This might take a few seconds on the first execution. So hang in there.
```

### Install marLo
 ```
git clone -b dev https://github.com/spMohanty/marlo
cd marlo
python setup.py install
```
## Requirement
DSC2 requires Python 3.4+, because it takes advantage of some new features introduced since Python 3.4. If you do not have Python 3 on your system it is strongly recommended that you install Python 3 from `conda`. If you have an older version of Python 3, please do not worry. You can still follow instructions below to install Python 3. The installer will also guide you to make it your default Python 3 so you do not have to remove your old installation.

We will use `miniconda`, which contains Python 3 plus `conda`, a package manager for Python like `cran` for R. Perhaps you have heard of `anaconda`, which is essentially `miniconda` plus over a hundred commonly used Python packages. DSC2 only depends on a few of the packages thus `miniconda` will serve the purpose.

### For Linux
```
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```

### For MacOS
Download the `conda` package from [here](https://repo.continuum.io/miniconda/Miniconda3-latest-MacOSX-x86_64.sh
), and install it via terminal command:
```
bash Miniconda3-latest-MacOSX-x86_64.sh
```

Follow the prompt to install it (use `ctrl+F` to quickly jump to the end of the Licenses if you have read them before). Be sure to add the installation path to your shell environment (the installation script will ask if you'd like this be configured automatically: say Yes unless you know what you are doing).

After the program is installed, you have to reload your `bash` profile. If you do not know what this means, just exit the current terminal and open up a new one.

## Released Versions
Versioned release can be found at https://github.com/stephenslab/dsc2/releases. You can download and decompress the package, then run:

```
cd src
conda install numpy pandas
python setup.py install
```

to install it. `DCS2` will automatically download and compile its dependent packages, among which `numpy` and `pandas` will take a while to install.

**Note: If you have a Mac and use [R](cran.r-project.org) only from RStudio (not from command line), then you might experience an error message in DSC2 installation complaining that R command is not found. This is because the link to your R program from Mac terminal was accidentally wiped, most likely from a major system update. In that case we suggest you download the same version of R from [cran](cran.r-project.org) and re-install it. The command line link will be recovered after install. **

## Developmental Version
Since some DSC2 features are directly implemented into `pysos` library, the developmental version of DSC2 requires developmental version of `pysos`. Therefore the latest `pysos` library has to be installed before updating DSC2:

```
git clone https://github.com/BoPeng/SOS.git
python setup.py install
```

Then install DSC2:

```
git clone https://github.com/stephenslab/dsc2.git
python setup.py install
```


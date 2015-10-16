1. If you have a previous version of the toolbox installed, remove it completely (including all externals like CVX and MPT).
2. Make sure that you have the following Matlab toolboxes.
       -   **Matlab Optimization Toolbox**. This toolbox is used by MPT (see below) for solving the quadratic programming problems.
       -   **Matlab Curve Fitting Toolbox**. This toolbox is used for interpolation.
       -   **Symbolic Math Toolbox**. This toolbox is used for a variable replacement.

3. Download ET from [https://github.com/SystemAnalysisDpt-CMC-MSU/ellipsoids/archive/2.1.zip](https://github.com/SystemAnalysisDpt-CMC-MSU/ellipsoids/archive/2.1.zip) and Unzip the file into the directory where you want the toolbox to be or clone the repository and 
switch to tag "2.1". Please note that there is no need to download neither MPT nor CVX manually, these toolboxes will be downloaded and installed automatically by the installation script. If you have previous versions of these toolboxes - please remove them.
4. Read the copyright notice.
5. run `start_matlab2015b_win64.bat` script from "install" subfolder. This will
      -   start Matlab
      -   automatically download CVX and MPT
      -   add all necessary files to Matlab path and configure CVX and MPT, add
6. (Optionally) run `elltool.test.run_tests` to make sure that everything works. All tests should pass.
7. To get started, read the README file carefully.

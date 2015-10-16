**Prerequisites**

**Matlab 2015b 32/64-bit or higher**.

 Also the following toolboxes are required:

-   **Matlab Optimization Toolbox**. This toolbox is used by MPT (see below) for solving the quadratic programming problems.
-   **Matlab Curve Fitting Toolbox**
-   **Symbolic Math Toolbox**
-   **CVX 2.1 build 1110** and **MPT 3.1**. No need to download these toolboxes manually, just let the installation script to download them.

**How to install**

-   checkout the latest development version source from master branch of [Ellipsoidal Toolbox Git Repository](https://github.com/SystemAnalysisDpt-CMC-MSU/ellipsoids.git) or download the latest source code snapshot from [https://github.com/SystemAnalysisDpt-CMC-MSU/ellipsoids/archive/master.zip](https://github.com/SystemAnalysisDpt-CMC-MSU/ellipsoids/archive/master.zip)

-   run `start_matlab2015b_win64.bat` script from "install" subfolder. This will
      -   start Matlab
      -   automatically download CVX and MPT
      -   add all necessary files to Matlab path and configure CVX and MPT, add
-   run `elltool.test.run_tests` to make sure that everything works. All tests should pass 

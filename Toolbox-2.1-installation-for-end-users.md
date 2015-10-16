1. If you have a previous version of the toolbox installed, remove it completely.

2. Download ET from [https://github.com/SystemAnalysisDpt-CMC-MSU/ellipsoids/archive/2.1.zip](https://github.com/SystemAnalysisDpt-CMC-MSU/ellipsoids/archive/2.1.zip) and Unzip the file into the directory where you want the toolbox to be or clone the repository and 
switch to tag "2.1"

3. Read the copyright notice.

4. run `start_matlab2015b_win64.bat` script from "install" subfolder. This will
      -   start Matlab
      -   automatically download CVX and MPT
      -   add all necessary files to Matlab path and configure CVX and MPT, add
-   run `elltool.test.run_tests` to make sure that everything works. All tests should pas
5. At this point, the directory tree of ET is added to the MATLAB path list. In order to save the updated path list, in your MATLAB window menu go to File --> Set Path… and click Save.

6. To get started, read the README file carefully.

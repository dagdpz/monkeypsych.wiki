# General installation
Copy dag_inputdlg_add_to_toolbox_matlab_uitools from root folder
to the location where inputdlg.m is located (e.g. C:\Program Files\MATLAB\R2014b\toolbox\matlab\uitools\) and rename it to dag_inputdlg.m

`rehash toolbox`

# ViewPoint eyetracking 


1. Install ViewPoint

2. Make sure the paths in \Interfaces\Windows\MATLAB\ViewPoint_EyeTracker_Toolbox\vpx_Initialize.m are correct

3. In case of fresh MATLAB installation, vpx_Initialize will give an error related to VPX_InterApp.dll and compiler.
In this case, follow on-screen suggestions and run "mex -setup -v". If no compiler was suggested by MATLAB, install one of freely available compilers (see e.g. http://www.mathworks.com/support/compilers/R2011b/win64.html).




There is a GDAL.dmg that will install on OSX but binds with the system python and won't work with your working python install. `pip install gdal` is the best way to bind to the python of your choice (eg, your system upgrade or virtualenv python). However, running `pip install gdal` on OSX attempts to compile gdal and this encounters some path issues. Tracing through these, I resolved the path issues as follows:

1. First create GDAL system files by running `pip install gdal` (thus generating errors). The next steps merely involve targeting the resulting errors.

1. Next, set CPATH in your environment. The compiler needs to know where to find GDAL headers:

    `export CPATH=/Library/Frameworks/GDAL.framework/Headers`

    Verify that your installation of GDAL lives in /Library/Frameworks on your system. I recommend adding the CPATH command to your .bashrc

1. Set symbolic links to put things where the GDAL compile script assumes they will be:

    `ln -s /Library/Frameworks/GDAL.framework/unix/lib/



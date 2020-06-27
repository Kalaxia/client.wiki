
As a good practice consider that file name are case sensitives for `load` and `preload`.
It is expected that when using windows inside the editor the loaded resources path are case insensitive (as NTFS is case insensitive).
However, when compiled, the executable might crash if the resources path are not written case sensitively.
It is advanced to compile the project inside a directory where only the files to run it are presents and test if the project runs.
To write the logs inside an output file `kalaxia.exe > log.txt`.
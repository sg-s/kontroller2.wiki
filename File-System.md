This page details:

* the files kontroller2 creates on the file system
* the location of these files

# List of all files kontroller2 will ever create:

1. output.k2 
2. input.k2 
3. [custom-name].mat

# dump files
`output.k2` and `input.k2` are temporary dump files created by `kontroller2` in the current directory. 

They hold the control signals written by the session and the data acquired by the session, and are created when data is recorded by kontroller2. kontroller2 streams data as it gets it to these two files, with the understanding that they will be cleaned up when recording stop. 
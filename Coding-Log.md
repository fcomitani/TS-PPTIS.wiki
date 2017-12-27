### 14/12 F
Added a few check and imports for the input files (topology, trajectory, etc...)
We need to decide if we want to keep mdtraj as a possibility or remove it completely.

### 15/12 G
Added a test trajectory
Implemented function for import colvar.
Added the extractFrame method, which extracts frame(s) with a CV value o range.
The bit that matches frames and colvar values if the strides are different needs
more work.

### 18/12 G
Moved extractFrame to tools.py.
Implemented initWindow. As of now it created the directory tree, generates a config file
and symlinks the original trajectory data to the data/ folder.
Added PAR file recognition and generation.

### 20/12 G
Minor aesthetic fixes.
Started implementing SetUpRun method for preparing the files for the dynamics.

### 27/12 F
Minor fixes.
- There are a number of files that are loaded but are not necessary (e.g. ndx) we need to decide if we want to keep them or not and make them the user's responsibility. If we keep them then we could use gmx check to make sure they are not corrupted (at the moment we check only if there's a file).
- I added a couple of minor things, but they are untested. Let me know if try them, otherwise I'll test them as soon as I have the chance. They are marked with the comment "UNTESTED!"
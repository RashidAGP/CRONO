Depth First Search
==================

Run ```make``` to generate the required executable, then run using the syntax explained below

To run with P number of threads, and an input file
  
   ```./dfs 1 P <input_file>```
   ```./dfs 1 4 sample.txt ``` => with 4 threads

  The input file can be used as:
  sample.txt
  OR any other file such as road networks from the SNAP datasets (e.g. A FaceBook Graph)
  https://snap.stanford.edu/data/

To run with parameters:

   ``` ./dfs 0 P N DEG ```
   ``` ./dfs 0 4 2048 6``` => 4 threads
**Notes**

The executable then outputs the time in seconds that the program took to run.

Welcome to the ConcurrentProgramming wiki!

**Requirement**

You are required to build a simple game using multithreading. The game (your program) accepts three arguments, n, t and m, where n >> t. After receiving the arguments, the program will sequentially create n random points. The points are floating point (floats or doubles) coordinates in a 1000 x 1000 region. NO two points should overlap. Each point is represented as an object containing the coordinates.

After that, your program will launch t threads. Each thread will randomly pick a pair of points to add an edge between them. Use an appropriate data structure to store the pair of connected points. However, NO point should be connected with more than one other point, i.e. each point could be used to form at most one edge (locking needed when forming an edge).
The program will run for m seconds, or when any one thread has failed to form a single edge after 20 attempts. Display the number of edges each thread was successfully created.

**Development tool**

-Netbeans 

**Issue encounter and solution**

There are a few issues that we have encounter during create this game:
1. We don't know how to create a thread.
2. We have a problem connecting the point to make an edge.
3. We have a problem preventing the edges connect to point that already been use.

Solution: 
1. We implement Runnable to create a thread.
2. We take random two-point that have been created, then check it first if it the same, 
   if not we connect it to create and edges.




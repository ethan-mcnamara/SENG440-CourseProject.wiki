Non-Optimized
------------------------
__Full-Execution without `-O3`__: The elapsed time is 0.122266 seconds    \
__Full-Execution with `-O3`__: The elapsed time is 0.063526 seconds       

The remaining values do not consider the `-O3` flag.    \
__Process-Frames (from Frame initialisation)__: The elapsed time is 0.056991 seconds    \
__SAD Calculation (From For-loop Beginning)__: The elapsed time is 0.067003 seconds     


Neon
------------------------
__Full-Execution__: The elapsed time is 0.059927 seconds  \
__Full-Execution with `-O3`__: The elapsed time is 0.014141 seconds   \

The remaining values do not consider the `-O3` flag.    \
__Process-Frames (from Frame initialisation)__: The elapsed time is 0.013947 seconds    \
__SAD Calculation (From For-loop Beginning)__: The elapsed time is 0.045955 seconds

Additional Optimisations (Optimisations accumulate):  \
__Adding Vector Halves and using vectors in Frame Declaration__:  The elapsed time is 0.046358 seconds   \
__Adding Local Variables to the SAD calculation__: The elapsed time is The elapsed time is 0.038148 seconds


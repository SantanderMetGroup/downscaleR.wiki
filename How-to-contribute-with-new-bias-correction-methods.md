
Each method for bias correction in `downscaleR` (e.g. "eqm", "scaling",etc.) is built as an independent simple function that operates over vectors, being `biasCorrection` the wrapper function that deals with data dimensionality and subsetting of `grid` objects. This code structure allows to easily add new methods for bias correction, by adding a single new function with no need of modifying the existing code. 

Users of downscaleR are highly encouraged to contribute with new bias correction methods. 

###Building the function 

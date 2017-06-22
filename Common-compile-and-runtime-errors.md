AttributeError: 'module' object has no attribute 'decoder'
----------------------------------------------------------
Check the following:
- Do you have ```swig``` installed?
- Is your compiler up to date?
- Are the dependencies up to date?
- Did you run ```sudo make install``` after compiling?
- Did you run ```sudo ldconfig``` after compiling?
- Does the ```CMAKE_INSTALL_PREFIX``` flag point to the parent of your OS's ```lib/``` folder?
- Were the Python modules installed to your Python2 ```site-packages``` directory?

If the answer to all of these questions is yes, then the error should be resolved.

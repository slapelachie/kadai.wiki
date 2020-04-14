# Installation

## Dependencies
- Linux
- A X11 compatible terminal emulator
- Python 3+

### Notes
All tests have been performed on Ubuntu and Arch, so there is no guarentee that it will work on any other distribution.

## Installation

### From PyPI (The Python Package Index)
This gets updated with every release I push, which is usually when I find the script to be stable enough to work without issues.

For a system wide install (requires superuser permissions), issue the command 
```
# pip install kadai
```

For a user only install, issue the command 
```
$ pip install --user kadai
```

This method requires `$HOME/.local/bin/` to be registered in the `PATH` environmental variable.
This can be achieved by adding `export PATH=$PATH:$HOME/.local/bin/` into your `.bashrc` or `.profile`.

### From source (github repo)
Installing from source is not recommended, as it may contain bugs or problems that I haven't fixed.
If you still want to go ahead issue the following commands

```
$ git clone https://github.com/slapelachie/kadai.git
$ cd kadai
```

If you want to install it system wide (requires superuser permissions), run
```
# pip install .
```
If you want to install it for the user, run
```
$ pip install --user .
```

## Running Tests
If you find the need to run tests, execute the following commands
```
$ git clone https://github.com/slapelachie/kadai.git
$ cd kadai
$ python setup.py develop
$ pip install --user pytest
$ pytest
```
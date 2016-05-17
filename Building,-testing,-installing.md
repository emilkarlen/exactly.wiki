Exactly is python program, and requires Python >= 3.4 (not tested on earlier version of Python 3).

Exactly has no dependencies no external libraries (i.e. on libraries other than the Python 3 standard library.)

The "setuptools" python package must be installed in order to build and install in the normal way.

    python3 setup.py build

    sudo python3 setup.py install


`exactly` can also be run directly from sources:

    python3 src/main-program-executor-for-test.py


To run `exactly`'s test suite:

    python3 test/run-test-suite.py

To run the test suite towards an installed program:

    python3 test/run-test-suite-towards-installed-program.py

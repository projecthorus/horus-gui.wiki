* Use stock Python 3.7 for Windows (no anaconda)
* Create and enter venv
* Install PyAudio from wheel here: https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyaudio  (pip install filename.whl)
* Then get rest of dependencies with: pip install -r requirements.txt
* Try and run pyinstaller startup.py, kill compilation
* Add a hidden-import to startup.spec file: https://github.com/pypa/setuptools/issues/1963#issuecomment-574265532
* Now run: pyinstaller startup.spec
* Should build OK!
* Drop in libhorus.dll built using instructions here: https://github.com/projecthorus/horusdemodlib/wiki/Building-under-Windows-using-MinGW.
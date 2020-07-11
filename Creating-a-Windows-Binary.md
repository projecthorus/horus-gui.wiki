* Use stock Python 3.7 for Windows (no anaconda)
* Create and enter venv
* Install PyAudio from wheel here: https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyaudio  (pip install filename.whl)
* Then get rest of dependencies with: pip install -r requirements.txt
* pip install pyinstaller
* Now run: pyinstaller horus-gui.spec
* Should build OK!
  * This will create a directory 'dist/horus-gui' with lots of files in it, including horus-gui.exe
* Drop in libhorus.dll built using instructions here: https://github.com/projecthorus/horusdemodlib/wiki/Building-under-Windows-using-MinGW.
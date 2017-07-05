Sometimes, you may want to run uPyLoader from source, for example when you want to use latest code and release was not yet published. 

In order to run it this way, first **clone the repository**.

The uPyLoader runs on Python3 and **requires PyQt5 and PySerial above version 3**. 
Use pip to download these two via `pip install PyQt5` and `pip install pyserial>=3.1.1`. OS-X users can also use script ` 	install_osx_dependencies.sh` in root directory provided by @sarusso to install dependencies automatically. 

Inside the cloned repository directory, use `python main.py` to run the application. Depending on your python setup, you may need to actually run it with `python3 main.py`. Try this if the application crashes on startup. Windows users may want to use `pythonw.exe` to run application without black console window.

If you are having problems downloading PyQt5 on Debian distro (Ubuntu, Mint,..), try `sudo apt-get install python3-pyqt5`.
Another way to obtain PyQt5 is by [installing from source]( http://pyqt.sourceforge.net/Docs/PyQt5/installation.html#building-and-installing-from-source).
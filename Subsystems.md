## Input Manager/Action Controller
To be added
	
## GUI
The GUI works through a main window made in app.py (format?), which in essence makes a box that the GUI operates within. The actual content of the GUI is made of a collection of modules.
### Modules
Within each module there are PyQT signals, which change the actual GUI and are not to go outside of the module they were created within. Each module also has one or more custom built event nodes which communicate with the ROS network at large, and also between the modules.  They operate based on multithreading in Python and spinning things, ask Benjamin for more details.
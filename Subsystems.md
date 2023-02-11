## Task Scheduler
The task scheduler works on the principle that only one task should be running at a time, as such it only allows one task to run at a time.

### Main Node
The main node is a ROS Node that advertises all the runnable tasks under one big umbrella. This node also handles running and cancelling running tasks through a service.
#### Run Task Service
This service takes an integer id as an input and sends back 'ok' to affirm the scheduler is in fact alive. This id is processed through an internal enum. The service canceles the current running task and runs the selected task.
#### To be added: Topic with the currently running task

### Tasks 
The tasks are designed to be autonomous or tele-op tasks that can be run from any robot state. (This is not confirmed)
The tasks are listed below:
- (To be listed here)

#### How to make a new task:
(To be added)

Essential: Nodes that advertise tasks under 1 umberella
Service - Int ID for a task conversted to an enum
Send it an integer, it will cancel whatever's running and run whatever is requested


## GUI

The GUI works through a main window made in app.py (format?), which in essence makes a box that the GUI operates within. The actual content of 
the GUI is made of a collection of modules.

### Modules

Within each module there are PyQT signals, which change the actual GUI and are not to go outside of the module they were created within. Each module also has one or more custom built event nodes which communicate with the ROS network at large, and also between the modules.  They operate based on multithreading in Python and spinning things, ask Benjamin for more details.

#### How to make a new module:
(To be added)
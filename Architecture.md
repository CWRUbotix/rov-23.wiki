## 1.1 Robot Operating System (ROS / ROS2)
Robot Operating System or (ROS, in our case, ROS version 2 or ROS 2) is not an operating system in the traditional sense. It’s easier to think of ROS as a communication network; it’s a system that facilitates the transfer of information from one point (called a node) to another.
### 1.1.1 ROS/Computer Terms
Package – A folder
Node – Each piece of software that interacts with the ROS network, generally there is one per file.
Topic – ROS’s variable, it has a type and can be accessed through the ROS network.
Publisher – Sends data to a topic - Like a setter in programming terms
Subscriber – Takes data from a topic - Like a getter in programming terms
Client – Sends a request to a server over the ROS network
Server – Acts on a request that a Client sends
### 1.2 Control Flow
FIgure 1 shows the logic flow for the 2022-2023 season. Expect something similar for the following years.

![image](Flowchart.png)

(Fill in with an explanation of the control flow, I can do that soon™)
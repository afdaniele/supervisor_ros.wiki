# Introduction

`supervisor_ros` is a ROS package that provides an interface to the [supervisor](http://supervisord.org/) process manager library. `supervisor_ros` allows you to manage your processes by interacting with the supervisor back-end via ROS services. In order to make it easy to use, this package uses the same names for functions and variables defined in the [original documentation](http://supervisord.org/api.html) for [supervisor](http://supervisord.org/).


# `supervisor` APIs as ROS services

`supervisor_ros` defines a ROS service for each API function in `supervisor`. A thorough documentation of these services follows.

## Usage example

You can interact with the `supervisor` back-end simply by calling a ROS service and passing the arguments as a YAML string. For example,

```
rosservice call /supervisor_ros/getProcessInfo "name: roscamera"
```

## Services

### Status and Control

#### getAPIVersion()
Return the version of the RPC API used by supervisord.

ROS Service: [GetAPIVersion](https://github.com/afdaniele/supervisor_ros/blob/master/srv/GetAPIVersion.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.getAPIVersion)

***

#### getSupervisorVersion()
Return the version of the supervisor package in use by supervisord.

ROS Service: [GetSupervisorVersion](https://github.com/afdaniele/supervisor_ros/blob/master/srv/GetSupervisorVersion.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.getSupervisorVersion)

***

#### getIdentification()
Return identifying string of supervisord.

ROS Service: [GetIdentification](https://github.com/afdaniele/supervisor_ros/blob/master/srv/GetIdentification.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.getIdentification)

***

#### getState()
Return current state of supervisord as a struct.

ROS Service: [GetState](https://github.com/afdaniele/supervisor_ros/blob/master/srv/GetState.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.getState)

***

#### getPID()
Return the PID of supervisord.

ROS Service: [GetPID](https://github.com/afdaniele/supervisor_ros/blob/master/srv/GetPID.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.getPID)

***

#### readLog(offset, length)
Read length bytes from the main log starting at offset.

ROS Service: [ReadLog](https://github.com/afdaniele/supervisor_ros/blob/master/srv/ReadLog.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.readLog)

***

#### clearLog()
Clear the main log.

ROS Service: [ClearLog](https://github.com/afdaniele/supervisor_ros/blob/master/srv/ClearLog.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.clearLog)

***

#### shutdown()
Shut down the supervisor process.

ROS Service: [Shutdown](https://github.com/afdaniele/supervisor_ros/blob/master/srv/Shutdown.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.shutdown)

***

#### restart()
Restart the supervisor process.

ROS Service: [Restart](https://github.com/afdaniele/supervisor_ros/blob/master/srv/Restart.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.restart)

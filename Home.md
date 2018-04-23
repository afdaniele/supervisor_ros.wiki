# Introduction

`supervisor_ros` is a ROS package that provides an interface to the [supervisor](http://supervisord.org/) process manager library. `supervisor_ros` allows you to manage your processes by interacting with the supervisor back-end via ROS services. In order to make it easy to use, this package uses the same names for functions and variables defined in the [original documentation](http://supervisord.org/api.html) for [supervisor](http://supervisord.org/).


# supervisor APIs as ROS services

`supervisor_ros` defines a ROS service for each API function in `supervisor`. A thorough documentation of these services follows.

## Usage example

You can interact with the `supervisor` back-end simply by calling a ROS service and passing the arguments as a YAML string. For example,

```
rosservice call /supervisor_ros/getProcessInfo "name: roscamera"
```

## Services

**NOTE:** ROS does not support default values in Service calls, thus all the default values defined in the original documentation of supervisor are lost in ROS. This means that you have to explicitly define all the arguments every time you call a ROS service.

<br/>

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


<br/><br/>
### Process Control

#### getProcessInfo(name)
Get info about a process named name.

ROS Service: [GetProcessInfo](https://github.com/afdaniele/supervisor_ros/blob/master/srv/GetProcessInfo.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.getProcessInfo)

***

#### getAllProcessInfo()
Get info about all processes.

ROS Service: [GetAllProcessInfo](https://github.com/afdaniele/supervisor_ros/blob/master/srv/GetAllProcessInfo.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.getAllProcessInfo)

***

#### startProcess(name, wait)
Start a process.

ROS Service: [StartProcess](https://github.com/afdaniele/supervisor_ros/blob/master/srv/StartProcess.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.startProcess)

***

#### startAllProcesses(wait)
Start all processes listed in the configuration file.

ROS Service: [StartAllProcesses](https://github.com/afdaniele/supervisor_ros/blob/master/srv/StartAllProcesses.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.startAllProcesses)

***


#### startProcessGroup(name, wait)
Start all processes in the group named ‘name’.

ROS Service: [StartProcessGroup](https://github.com/afdaniele/supervisor_ros/blob/master/srv/StartProcessGroup.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.startProcessGroup)

***

#### stopProcess(name, wait=True)
Stop a process named by name.

ROS Service: [StopProcess](https://github.com/afdaniele/supervisor_ros/blob/master/srv/StopProcess.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.stopProcess)

***

#### stopProcessGroup(name, wait)
Stop all processes in the process group named ‘name’.

ROS Service: [StopProcessGroup](https://github.com/afdaniele/supervisor_ros/blob/master/srv/StopProcessGroup.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.stopProcessGroup)

***

#### stopAllProcesses(wait)
Stop all processes in the process list.

ROS Service: [StopAllProcesses](https://github.com/afdaniele/supervisor_ros/blob/master/srv/StopAllProcesses.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.stopAllProcesses)

***

#### signalProcess(name, signal)
Send an arbitrary UNIX signal to the process named by name.

ROS Service: [SignalProcess](https://github.com/afdaniele/supervisor_ros/blob/master/srv/SignalProcess.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.signalProcess)

***

#### signalProcessGroup(name, signal)
Send a signal to all processes in the group named ‘name’.

ROS Service: [SignalProcessGroup](https://github.com/afdaniele/supervisor_ros/blob/master/srv/SignalProcessGroup.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.signalProcessGroup)

***

#### signalAllProcesses(signal)
Send a signal to all processes in the process list.

ROS Service: [SignalAllProcesses](https://github.com/afdaniele/supervisor_ros/blob/master/srv/SignalAllProcesses.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.signalAllProcesses)

***

#### sendProcessStdin(name, chars)
Send a string of chars to the stdin of the process name.

ROS Service: [SendProcessStdin](https://github.com/afdaniele/supervisor_ros/blob/master/srv/SendProcessStdin.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.sendProcessStdin)

***

#### sendRemoteCommEvent(type, data)
Send an event that will be received by event listener subprocesses subscribing to the RemoteCommunicationEvent.

ROS Service: [SendRemoteCommEvent](https://github.com/afdaniele/supervisor_ros/blob/master/srv/SendRemoteCommEvent.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.sendRemoteCommEvent)

***

#### reloadConfig()
Reload the configuration.

ROS Service: [ReloadConfig](https://github.com/afdaniele/supervisor_ros/blob/master/srv/ReloadConfig.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.reloadConfig)

***

#### addProcessGroup(name)
Update the config for a running process from config file.

ROS Service: [AddProcessGroup](https://github.com/afdaniele/supervisor_ros/blob/master/srv/AddProcessGroup.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.addProcessGroup)

***

#### removeProcessGroup(name)
Remove a stopped process from the active configuration.

ROS Service: [RemoveProcessGroup](https://github.com/afdaniele/supervisor_ros/blob/master/srv/RemoveProcessGroup.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.removeProcessGroup)


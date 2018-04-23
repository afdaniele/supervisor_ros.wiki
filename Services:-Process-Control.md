#### getProcessInfo(name)
Get info about a process named name.

ROS Service: [GetProcessInfo](https://github.com/afdaniele/supervisor_ros/blob/master/srv/GetProcessInfo.srv)
<br/>
**NOTE:** The response of this service is a [ProcessInfo](https://github.com/afdaniele/supervisor_ros/blob/master/msg/ProcessInfo.msg) message.
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.getProcessInfo)

***

#### getAllProcessInfo()
Get info about all processes.

ROS Service: [GetAllProcessInfo](https://github.com/afdaniele/supervisor_ros/blob/master/srv/GetAllProcessInfo.srv)
<br/>
**NOTE:** The response of this service is a list of [ProcessInfo](https://github.com/afdaniele/supervisor_ros/blob/master/msg/ProcessInfo.msg) messages.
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

#### stopProcess(name, wait)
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


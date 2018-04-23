#### readProcessStdoutLog(name, offset, length)
Read length bytes from name’s stdout log starting at offset.

ROS Service: [ReadProcessStdOutLog](https://github.com/afdaniele/supervisor_ros/blob/master/srv/ReadProcessStdOutLog.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.readProcessStdoutLog)

***

#### readProcessStderrLog(name, offset, length)
Read length bytes from name’s stderr log starting at offset.

ROS Service: [ReadProcessStdErrLog](https://github.com/afdaniele/supervisor_ros/blob/master/srv/ReadProcessStdErrLog.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.readProcessStderrLog)

***

#### tailProcessStdoutLog(name, offset, length)
Provides a more efficient way to tail the (stdout) log than readProcessStdoutLog().

ROS Service: [TailProcessStdOutLog](https://github.com/afdaniele/supervisor_ros/blob/master/srv/TailProcessStdOutLog.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.tailProcessStdoutLog)

***

#### tailProcessStderrLog(name, offset, length)
Provides a more efficient way to tail the (stderr) log than readProcessStderrLog().

ROS Service: [TailProcessStdErrLog](https://github.com/afdaniele/supervisor_ros/blob/master/srv/TailProcessStdErrLog.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.tailProcessStderrLog)

***

#### clearProcessLogs(name)
Clear the stdout and stderr logs for the named process and reopen them.

ROS Service: [ClearProcessLogs](https://github.com/afdaniele/supervisor_ros/blob/master/srv/ClearProcessLogs.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.clearProcessLogs)

***

#### clearAllProcessLogs()
Clear all process log files.

ROS Service: [ClearAllProcessLogs](https://github.com/afdaniele/supervisor_ros/blob/master/srv/ClearAllProcessLogs.srv)
<br/>
Original Documentation: [link](http://supervisord.org/api.html#supervisor.rpcinterface.SupervisorNamespaceRPCInterface.clearAllProcessLogs)
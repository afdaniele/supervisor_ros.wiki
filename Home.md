# Introduction

`supervisor_ros` is a ROS package that provides an interface to the [supervisor](http://supervisord.org/) process manager library. `supervisor_ros` allows you to manage your processes by interacting with the supervisor back-end via ROS services. In order to make it easy to use, this package uses the same names for functions and variables defined in the [original documentation](http://supervisord.org/api.html) for [supervisor](http://supervisord.org/).


# supervisor APIs as ROS services

`supervisor_ros` defines a ROS service for each API function in `supervisor`. A thorough documentation of these services follows.

## Usage example

You can interact with the `supervisor` back-end simply by calling a ROS service and passing the arguments as a YAML string. For example,

```
rosservice call /supervisor_ros/getProcessInfo "{name: roscamera}"
```

## Services

**NOTE:** ROS does not support default values in Service calls, thus all the default values defined in the original documentation of supervisor are lost in ROS. This means that you have to explicitly define all the arguments every time you call a ROS service.

* [Services: Status and Control](https://github.com/afdaniele/supervisor_ros/wiki/Services:-Status-and-Control)
* [Services: Process Control](https://github.com/afdaniele/supervisor_ros/wiki/Services:-Process-Control)
* [Services: Process Logging](https://github.com/afdaniele/supervisor_ros/wiki/Services:-Process-Logging)

**NOTE:** The _System Methods_ defined by supervisor are not implemented in `supervisor_ros` because they are already provided by ROS (e.g., `rosservice list`).
# Gazebo中使用URDF
如果需要在gezebo中使用URDF，还需要在其中添加一些额外的功能，具体参见：
* 配置关节、连杆：https://classic.gazebosim.org/tutorials?tut=ros_urdf&cat=connect_ros
* 配置传感器：https://classic.gazebosim.org/tutorials?tut=ros_gzplugins&cat=connect_ros

这些配置对于Gazebo仿真而言是必要的。

# 本项目中的相关配置

在本项目中，充分利用xacro的功能，在[rrbot.gazebo](https://github.com/zitongbai/learn_gazebo_ros_control/blob/main/rrbot_description/urdf/rrbot.gazebo)中设置gazebo相关的内容，然后在[rrbot.xacro](https://github.com/zitongbai/learn_gazebo_ros_control/blob/main/rrbot_description/urdf/rrbot.xacro)中通过include的方式引入rrbot.gazebo。

可以看出，在[rrbot.gazebo](https://github.com/zitongbai/learn_gazebo_ros_control/blob/main/rrbot_description/urdf/rrbot.gazebo)中，主要是关于关节、连杆、传感器、传动（transmission）等的配置。

```mermaid
graph TB

A(rrbot.xacro) --include--> B(rrbot.gazebo) --> B1[Gazebo相关配置]
A --include--> C(material.xacro) --> C1[定义的一些材质，如颜色等]
```

# Gazebo，启动！

配置完成之后，即可启动gazebo并加载配置后的xacro文件。具体见：https://github.com/zitongbai/learn_gazebo_ros_control/blob/main/rrbot_gazebo/launch/rrbot_world.launch




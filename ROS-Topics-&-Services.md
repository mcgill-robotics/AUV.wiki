# This Page is Under Development

We are still determining the ROS Topics to be used for this edition of the AUV's software. In the meantime, we provide details on how this page is structured and formatted.

## How to Document a Topic

Each topic is to be listed at <u>Heading level 2</u> ('##' in markdown) within the next section ([List of Topics](#list-of-topics-wip)), and contain the following details:
1. A <u>simple description</u> of how the topic is used.
2. The <u>message type</u>  used for the topic.
    - Use a 'Python import statement' format "**\<package>.\<path>.\<to>.\<file>.\<class>**" and hyperlink it (when possible).
    - For example: *Humble's standard message type Bool would be* "**[std_msgs.msg.Bool](https://docs.ros.org/en/humble/p/std_msgs/msg/Bool.html)**".
3. All <u>references/uses of the topic</u>  in the codebase:
    - Separate the references by use case (**Subscriber** or **Publisher**).
    - Go down to file-level depth (do not go deeper, e.g. to line number) and add a hyperlink to the file for the convenience of others.
    - Group these file-level references by package, and present them in a table with two columns: **Package** and **File**.
    - For example: *If a package named **Sensors** had two files in which the topic was being subscribed to, the **Subscriber References** table would be*:
        | Package    | File |
        | ---------- | ---- |
        | Sensors    | [/sensors/sensors/file1.py](../blob/main/ros2_ws/src/sensors/sensors/file1.py) <br> [/sensors/sensors/file2.py](../blob/main/ros2_ws/src/sensors/sensors/file2.py) |


See the first entry below (`/controls/effort`) as an example that meets these requirements. You can use it as a template to document other topics.


## How to Document a Service

Requirements not yet defined.


# List of Topics (WIP)

## `/controls/effort`

The net force and torque being applied to the AUV by the thrusters.

**Message Type: [geometry_msgs.msg.Wrench](https://docs.ros.org/en/humble/p/geometry_msgs/msg/Wrench.html)**

**Publisher References:**

| Package    | File |
| ---------- | ---- |
| Controls   | [/controls/src/superimposer.py](https://github.com/mcgill-robotics/AUV-2025/blob/noetic/catkin_ws/src/controls/src/superimposer.py) |
| Planner    | [/planner/src/substates/utility/controller.py](https://github.com/mcgill-robotics/AUV-2025/blob/noetic/catkin_ws/src/planner/src/substates/utility/controller.py) |
| Propulsion | [/propulsion/src/drytest.py](https://github.com/mcgill-robotics/AUV-2025/blob/noetic/catkin_ws/src/propulsion/src/drytest.py) |

**Subscriber References:**

| Package    | File |
| ---------- | ---- |
| Propulsion | [/propulsion/src/thrust_mapper.py](https://github.com/mcgill-robotics/AUV-2025/blob/noetic/catkin_ws/src/propulsion/src/thrust_mapper.py) |


# List of Services (WIP)

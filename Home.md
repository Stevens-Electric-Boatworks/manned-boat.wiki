
![](https://raw.githubusercontent.com/Stevens-Electric-Boatworks/Manned-Boat/refs/heads/main/_readme_imgs/logo_wiki.png)

> [!WARNING]
> This documenation is currently no longer being maintained. We are now moving to our permanent location at [docs.stevenseboat.org](https://docs.stevenseboat.org). 


Welcome to the Stevens Electric Boatworks Control Systems Documentation. This wiki will try to catalog all of the information required to setup, program, and operate the boat safely. 

Do you have log data files (ROS Bag files) from the Boat and want to extract only specific data into a `.csv`? Look at the [`data_extractor_scripts`](https://github.com/Stevens-Electric-Boatworks/manned-boat/tree/main/data_extractor_scripts) directory of this project.


> [!NOTE]
> This wiki is a constant work in progress, and may be out of date at times. Please contact someone on the control systems team for the most up-to-date information.

> [!TIP]
> If you are a member of the control systems team, please visit the [internal docs](https://github.com/Stevens-Electric-Boatworks/internal-docs/) for further information.

Visit the pages of this wiki to learn more about the boat, design decisions, and tips for navigating and building the codebase.

Furthermore, visit our website at [stevenseboat.org](https://stevenseboat.org) to learn more about the other aspects of the team.
## Boat Software Technical Breakdown

![](https://github.com/Stevens-Electric-Boatworks/Manned-Boat/blob/main/diagrams/overall_system_diagram_v3.png?raw=true)
![](https://github.com/Stevens-Electric-Boatworks/Manned-Boat/blob/main/diagrams/ros_system_diagram_v3.png?raw=true)

For an overview of the entire tech stack, visit the [technical breakdown wiki page.](Technical-Breakdown)
## Getting Started (Boat Side)

The way to get started is to visit the [Getting Started (Boat Deployment)](Getting-Started-(Boat-Deployment)) page. This guide is meant for deployment of the code onto the boat, preparing start scripts, and having a functional control system. Keep in mind that having a solid understanding of Robot Operating System 2 is **highly encouraged** (see the next paragraph for more details).

Next, to develop software for the boat, **it is strongly encouraged** that you follow the official[ ROS2 Kilted Kaiju Tutorials](https://docs.ros.org/en/kilted/Tutorials.html). We specifically encourage following the below tutorials to have a complete understanding of ROS2 for our codebase (it primarily uses Python).
* Installation
* All of `Beginner: CLI Tools`
* The following in the `Beginner: Client Libraries`
	* Using Colcon to Build Libraries
	* Creating a workspace
	* Creating a package
	* Simple publisher/subscriber
	* Simple service/client
	* Creating custom msg/srv files
	* Implementing custom interfaces
	* Using parameters in a class
* The following in `Intermediate`
	* `Launch`
	* Monitoring for Parameter Changes

Once a solid grasp of the fundamentals is achieved, it is then recommended to follow our internal codebase documentation (coming soon!).

## Getting Started (Shore Side)

The software for the shore side can be found at the following links, including build instructions, and deployments.

* Website: [`Dakdot/eboat-client`](https://github.com/Dakdot/eboat-client)
* Backend Server: [`Dakdot/eboat-client`](https://github.com/Dakdot/eboat-server)

## ROS Bag Data Extraction

Have ROS Bag files from the Boat and want to extract specific boat data? Look at the [`data_extractor_scripts`](https://github.com/Stevens-Electric-Boatworks/manned-boat/tree/main/data_extractor_scripts) directory of this project.

## Contact 
Ishaan Sayal - [isayal@stevens.edu](mailto:isayal@stevens.edu)

> [!NOTE]
> Further documentation is always coming soon.





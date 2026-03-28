# Prerequisites  

Materials Needed:
* Raspberry PI (4 Model B, or 5)
* KVaser/SocketCAN USB-to-CAN Adapter
* USB Stick with 8gb of free space
	* For Ubuntu Install
* Sixfab Cellular Hat
* Mouse/Keyboard/Display with HDMI
* micro-hdmi to HDMI adapter

## Raspberry PI Setup

### Ubuntu Installation 

This guide will use `Ubuntu Server 24.04 LTS`, since it is required by the version of ROS that we will be running (Kilted Kaiju). 

To get started, visit the Ubuntu install page, and download [`Ubuntu Server 24.04 LTS (ARM)`](https://cdimage.ubuntu.com/releases/24.04/release/ubuntu-24.04.3-live-server-arm64.iso?_gl=1*16cejv1*_gcl_au*MTgxMzU5ODkyNS4xNzU2NjYzNjU0)
You should also download a flashing utility, such as [`BalenaEtcher`](https://etcher.balena.io/). Use either BalenaEtcher or your own tool to install the Ubuntu Installer to the Raspberry Pi. You can find instructions online on how to install an operating system onto a computer.

>[!TIP]
>Be careful when deciding how to install Ubuntu onto the Raspberry Pi. The most reliable method for us, is to use the Ubuntu server installer directly from their website, use BalenaEtcher to flash the installer onto a USB stick, plug the USB stick into the Raspberry Pi, and use the Ubuntu installer to configure the operating system.
>
>Using the Raspberry Pi Imaging Tool can work, but has limited configuration options, and has been unreliable in the past.



### Ubuntu Configuration
https://github.com/ros2/ros2/issues/1621#issuecomment-3716728427

The following instructions is the recommended setup for the Raspberry Pi, to match the convention used in this guide, and in the codebase (including startscripts.). 

>[!WARNING]
>If you deviate from these suggested naming schemes, you will have to rename start scripts, code, and other files in the source code to match your new convention.

* Username: `rpi`
* Password: `rpi`
* Computer Name: `rpi-node-X`, where X is the node # (relevant if using multiple nodes)
	* Node #0 (1 raspberry PI) is `rpi-node`
	* Node #1 (2 raspberry PI's) is `rpi-node-1`
* Login automatically
* Networking
		* `eth0` - Link Local Only 
			* We will use `{computer_name}.local` as the primary way to connect
* Ensure you enable `ssh` with a password to be able to login to the Pi remotely

> [!TIP]
> You should connect the Pi to a WiFi hotspot on your phone without a password for the Pi to connect to. This way, you just have to connect to the hotspot to talk to the Pi, and don't need to connect the Pi to `Stevens-Net`/`Stevens-IOT`/`Stevens-Guest`

## Ubuntu Post-Install Configuration

These steps will make it much easier to use the OS, and also help with debugging. 

1) First, install `avahi` for mDNS with `$ sudo apt install avahi` 
	* mDNS allows you to connect/talk to the pi via an IP/DNS of `{computer_name}.local`
2) Install `network-manager` with `$ sudo apt install network-manager`
	* It makes it much easier to be able to manage network connections with this utility
	* There is also a TUI application to make it much easier to work with if you don't want to use the CLI

# ROS Install (Kilted Kaiju) 
* Follow the [ROS2 Kilted Kaiju install instructions](https://docs.ros.org/en/kilted/Installation/Ubuntu-Install-Debs.html)
	* Specifically, follow sections below:
		* "set-locale"
		* "Enable Required Repos"
		* "Install Dev Tools"
		* Install ROS Base **WITHOUT** the GUI
		* "Setup environment"
			* `$ source /opt/ros/kilted/setup.bash`
			* It is also recommended to add the command to the bottom of your `.bashrc`, so it runs on every shell session
	* Restart your shell session
* We will now install some dependencies that are needed
	* Run `$ pip install --break-system-packages websockets canopen pyserial pynmea` (needed for Shore, Motor, Serial, and Motion)
		* Since the default apt packages are usually outdated, we will use `pip` to install them 

> [!NOTE]
> C++ code has been merged into the `main` branch, so the next step is now necessary.

* To build C++ modules, do the following:
	* Run `$ git submodule update --init --recursive` to initialize and download dependencies
	* Run `$ sudo apt install nlohmann-json3-dev` to install the C++ JSON library

> [!WARNING]
Do not use `apt` to install python packages, as they are usually very out-of-date
# Code Install/Setup


> [!TIP]
> (OPTIONAL) You should authenticate with GitHub at this point, so you can make commits from the boat. Run `$ sudo apt install gh -y` to install the GitHub CLI, then run `$ gh auth login`, and make sure to authenticate with Git.

* We will now clone the GitHub repository
	* `$ git clone https://github.com/Stevens-Electric-Boatworks/manned-boat.git eboat_src`
	  
> [!WARNING]
> The start scripts run assuming that the Git repo is contained in `eboat_src`

* We will now try to build the code
	* Go to `~/eboat_src/ros_ws`
	* run `$ colcon build --symlink-install`
		* The `--symlink-install` flag exists to provide better compatibility with IDE's, since the build files will now point to the original python source code, making it so that we don't have to keep rebuilding to get updated sources for our IDE 

 > [!TIP]
 > (OPTIONAL) We will now add a convenience command for development, which will enter our `ros_ws`, and run `$ source install/setup.bash` from one single command,
 > * In your `~/.bashrc` file, insert at the bottom `alias eboat="cd ~/eboat_src/ros_ws/ && source install/setup.bash"`
 > * Run `$ source ~/.bashrc`
 > 
 > You can now open a new terminal window, run `eboat`, and be ready to use any ROS2 command (`ros2 launch/run/topic/...`), with all your environment variables set.
# Running Code in Test Mode
* We will now try to run the test node. For this example, we will switch to the `pre-navy-testing` branch, as that has the latest code at the time of writing (`10/12/2025`)
	* Run `$ eboat`
	* Run `$ git checkout pre-navy-testing`
	* Run `$ rm -rf build install log`
		* We are cleaning up possible build files from the previous branch
		* **This is good practice when switching branches, as having old build files can screw you over**
	* Rerun `$ colcon build --symlink-install`
	* Rerun `$ eboat` so we source the new files
	* Run `$ ros2 launch launch/test_eboat_allnodes.yaml`
		* Press `CTRL + C` to stop
	* If you wish to run the real code that actually takes in ***real*** data from the CAN motor controller, use the `eboat_canmotor.yaml` launch file instead (as of `10/13/2025`)
		* `$ ros2 launch launch/eboat_canmotor.yaml`

> [!CAUTION]
> The build and deployment process for ROS2 is very particular, and there are a number of considerations that you need to be aware of to ensure that you are deploying the correct code. 
> 1) Running `$ colcon build [...]` will result in the `build`, `install`, `logs` files being stored wherever you ran the command. This means that that the `$ source install/setup.bash` **will** end up depending on what folder you are in. And if you have multiple terminal windows open, in different directories, running the `source` command will result in you actually using completely different files than what you intended.
>    To avoid this, make sure that you are always running `$ colcon build` in a consistent place (such as in `eboat_src/ros_ws`) to prevent mixups
> 2) Make sure that whenever you are switching branches, you run `$ rm -rf build install logs` to wipe any old build files (including build files of old nodes), before rerunning `colcon build`, and running `$ source install/setup.bash` (or `$ eboat` if you setup the command)

# Setup Internal Display
## Setup ROSBridge

This will install `rosbridge` so we can run the internal display. 

* Run the following install command
	* `$ sudo apt-get install -y ros-kilted-rosbridge-server`
* Run `$ source /opt/ros/kilted/setup.bash` to pick up the new stuff
* Run `$ eboat` (or source the `ros_ws`), so `rosbridge` can pick up the custom interfaces and messages for our topics
* You should be able to now manually run `ros2 launch rosbridge_server rosbridge_websocket_launch.xml`, but this will automatically be handled by the startup script in the next section

## IN-PROGRESS: Internal Display Setup
The graphical component of the internal display is run by a React web application (built with Vite) running in a Chromium window in fullscreen kiosk mode (i.e. it cannot be closed or exited by the user). The React application communicates with the ROS systems via `rosbridge`, which simply exposes a WebSocket internally.

Ubuntu Server does not ship with a window manager by default, so we need to install one. It is possible to use any window manager, however for this project we've chosen to use [`i3`](https://github.com/i3/i3). It is a lightweight X window manager with sensible defaults, so it allows us to start a graphical interface without needing an entire desktop environment (like GNOME or KDE), but still allowing us to interact with the system for development and debugging purposes.

> [!NOTE]
> `i3` is not like most other desktop environments (Windows, macOS, etc.) as it is designed to be usable only with a keyboard. When you start i3, each application you open splits the screen into sections rather than stacking windows. You control i3 primarily with keyboard shortcuts: for example, Mod+Enter (usually the Windows key or Alt) opens a new terminal, Mod+d launches applications through dmenu, Mod+Arrow keys or Mod+h/j/k/l move focus between windows, and Mod+Shift+Arrow moves windows around. You can split windows horizontally or vertically using Mod+v or Mod+h, close them with Mod+Shift+q, and switch between workspaces with Mod+number keys. Configuration is done by editing the plain-text file at `~/.config/i3/config`, where you can customize key bindings, startup programs, colors, and bar behavior.

### Install packages

Run `$ sudo apt install -y chromium-browser i3 x11-xserver-utils xinit lightdm alacritty thunar`.

This includes the following packages:

* `chromium-browser`: The Chromium web browser
* `i3`: The i3 window manager
* `x11-xserver-utils`: Allows for changing X server settings, we will use this later
* `xinit`: To start the X server manually
* `lightdm`: Display manager that will auto-login and start i3
* `alacritty`: GPU-powered terminal emulator (optional, but recommended since it is more customizable than xterm)
* `thunar`: File system browser (optional, but useful)

### Set up server to display 

Run `$ startx` to start i3. The first time you start i3, it will ask if you'd like to generate a configuration file. Press Enter to select yes. It will then ask you to select a modifier key (referred to as Mod). Select between either Alt or Meta (the Windows/Command key). The selection is up to preference, just make sure you remember what you chose. If you want inspiration, I usually choose Alt. 🤷‍♂️

> [!TIP]
> If you have never used i3 before, now is a good opportunity to take a few minutes to practice. Try opening a Terminal window (Mod + Enter), starting a program like thunar or Chromium from dmenu (Mod + D, and then start typing the name of the program), exiting windows (Mod + Shift + Q).

> [!TIP]
> (OPTIONAL) By default, i3 does not use Alacritty to start a terminal emulator and uses xterm or urxvt instead. To change this behavior, run `$ sudo update-alternatives --config x-terminal-emulator`. You will then be presented with a list of possible terminal emulators to select from; choose the option for Alacritty.

### Post-install configuration

1. Clone and deploy display frontend
1. Setup autologin
2. Setup Chromium autostart
3. Disable screen locking

> [!TIP]
> After setting up Chromium autostart, Chromium will always start up in full screen mode as soon as the i3 session starts (obviously – we set that up). Note that i3 will allow you to quit it with Mod + Shift + Q, and you can still switch workspaces when Chromium is open. Keep in mind, however, that if you would like to open up another Chromium window, you'll need to kill the kiosk one first.

# Installing Start Scripts for Launch

These start scripts will run on launch to start running all of the code for testing. 

> [!TIP]
> **If you want to stop all of the code that is running, run `pkill -f ros`, which will kill anything that is ROS related**
> This will likely be needed for development on the boat, to stop the automatically started ROS nodes so you can manually run them whenever you desire.

* Copy `~/eboat_src/startup.bash` to `~/startup.bash`
	* Command is `$ cp ~/eboat_src/startup.bash ~/startup.bash`
* Run `$ crontab -e`, and add this to the crontab script
	* `@reboot mkdir -p /home/rpi/script_logs && /home/rpi/startup.bash > /home/rpi/script_logs/latest_log.txt`
* Run `$ sudo crontab -e`, and add this to the crontab script
	* `@reboot ip link set can0 type can bitrate 500000 && ip link set up can0`
	* This will bring up the socketcan `can0` interface so we can use it

> [!IMPORTANT]
> The KVaser USB-to-CAN bus adapter **NEEDS** to be plugged in **BEFORE** starting the Raspberry Pi, or else the `can0` SocketCAN interface will never be brought up by the script. If you plug it in after bootup, you will need to manually run the commands as `sudo`

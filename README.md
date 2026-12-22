# CS7389K Advanced Robotics and Autonomous Systems

## Assignment 1: Driving, Mapping, and Navigating with a Simulated Robot

**Authors:** Minhyuk Park, Tsz-Chiu Au, and MD Sameer Iqbal Chowdhury

## Introduction

In this assignment, you will set up the software for this course and use it to control a robot in a simulator. The robot is the ROBOTIS TurtleBot3 Waffle Pi with a robot arm. The simulator is a program called Gazebo, which shows a virtual robot in a virtual room. You will drive the robot with the keyboard, build a map of the room, and then let the robot drive to a goal by itself. You will use the same skills with the real robot in the next assignment.

The robot is controlled with ROS 2 (Robot Operating System 2), a set of tools that lets many small programs work together to run a robot. Each of these programs is called a node. We use the ROS 2 version called Humble.

You are not required to write any code. You will run the provided programs, change one setting, and observe how it affects the robot.

**How to use this guide.** Please complete the steps in the order given. Each step begins with what you will learn. After the important commands, we show an example of the output that you should see, so that you can check your own results. Small differences, such as numbers and timestamps, are normal.

**Getting help.** The Doctoral Instructor Assistant can be contacted only by email at vsj23@txstate.edu. Please do not contact the instructor with questions about the assignments.

---

## Submission Requirements (Please Read Before You Begin)

You will submit **four video clips**. Every step that requires a recording is marked with "Recording required" at the very beginning of the step, so you will always know when to record.

**Rules for all clips**

1. Each clip must be **one continuous recording with no editing**. Please do not cut, trim, speed up, or join any parts. If something goes wrong during a clip, please record the whole clip again from the beginning.
2. Please film the clips with a phone or a camera. The film must show the computer screen, with the terminals, the Gazebo window, and the RViz window that the step uses, while one team member narrates what is happening.
3. At the beginning of Clip 1, please show the face of every team member and say each member's name.
4. Please name every clip with the convention `Assignment1_Group<number>_Clip<number>`. For example, the second clip of Group 2 is named `Assignment1_Group2_Clip2`.
5. Please upload each clip to YouTube and set its visibility to **Unlisted**. Please use the clip name as the video title. Please do not upload the raw video files to Canvas.
6. **Every team member** must paste all four links into Canvas under **Assignment 1**, even if the team recorded the clips together.
7. Source code is **not** required for this assignment.

**The four clips**

| Clip | File name (Group 2 as an example) | What the clip must show |
| --- | --- | --- |
| 1 | `Assignment1_Group2_Clip1` | The faces and names of all team members, and the simulated robot driving forward, driving backward, turning left, and turning right. |
| 2 | `Assignment1_Group2_Clip2` | The map growing in RViz while you drive the robot, and the command that saves the finished map. |
| 3 | `Assignment1_Group2_Clip3` | The robot driving by itself to two goals, one in an open area and one behind an obstacle, with the planned path visible in RViz. |
| 4 | `Assignment1_Group2_Clip4` | The robot's behavior after you change one setting, while the narrator explains the change. |

---

## Before You Begin: What You Need and Which Terminal to Use

**The Remote PC.** In this course, the **Remote PC** is the laptop that has been provided to you in the robot room. Everything in this assignment is done on this laptop, and all of the programs that you need are already installed on it.

**Using your own computer (optional).** You may use your own computer instead if it has an Nvidia graphics card and runs Ubuntu 24.04. We cannot help you fix problems on your own computer. If you choose this option, please complete the [appendix](#appendix-optional-using-your-own-computer) first, and then start this guide at Step 5.

**Network.** The laptop needs the regular WiFi with internet access for Steps 3 and 4. The other steps run on the laptop alone. You do not need the robot's network, `small_blue_wifi`, in this assignment.

**Which terminal to use.** This assignment uses two kinds of terminals, and each step tells you which one to open.

| Terminal | How to recognize it | Used for |
| --- | --- | --- |
| Laptop terminal (ordinary, no Docker) | The line begins with your group's username, for example `group2@` | Starting the container, and editing files |
| Docker terminal | The line begins with `root@` | Every command that begins with `ros2` |

**How to stop a program.** Please click on the terminal in which the program is running and press `Ctrl+C`. Please wait until the line that begins with `root@` appears again. When a step asks you to stop all programs, please do this in every Docker terminal.

---

## Step 1: Watch a Video About Docker

**What you will learn:** You will learn what a Docker container is, because all of the software for this course runs inside one.

Please watch the following video: <https://www.youtube.com/watch?v=Gjnup-PuquQ>

A Docker container is a self-contained environment that holds a program together with all of the software that it depends on. Because everything is packaged together, the program runs in the same way on every computer.

---

## Step 2: Log In to the Laptop

**What you will learn:** You will set up your group's account on the laptop.

Please log in to the account that matches your group number. For the first login, the password is the same as your group's name. For example, the password for `group1` is `group1`. Please do not log in to the account of another group.

The following command changes your password, which protects your group's work. Please open an ordinary terminal, and copy and paste the command and run it:

```bash
passwd
```

The command asks for the current password once and for the new password twice. Nothing appears on the screen while you type a password, and this is normal. Then you will see something like this:

```text
passwd: password updated successfully
```

Please share the new password with your team members.

---

## Step 3: Download the Course Files

**What you will learn:** You will create the folder that you will use for the whole course.

**Network required: the regular WiFi with internet access.**

Please perform this step in an ordinary **laptop terminal**. The following lines create the folder `turtlebot_docker` with a folder `my_code` inside it, download (clone) the assignment repository from GitHub, and copy the two files that describe the Docker container. Please copy and paste them and run them:

```bash
mkdir -p ~/turtlebot_docker
cd ~/turtlebot_docker
mkdir -p my_code
git clone https://github.com/MSIChowdhury/Robotics_Assignment_1.git
cp Robotics_Assignment_1/Dockerfile Dockerfile
cp Robotics_Assignment_1/docker-compose.yml docker-compose.yml
```

Then you will see something like this:

```text
Cloning into 'Robotics_Assignment_1'...
remote: Enumerating objects: 40, done.
...
```

---

## Step 4: Build the Docker Container

**What you will learn:** You will build the container that holds ROS 2, Gazebo, and all of the other software for this course. You only need to do this once.

**Network required: the regular WiFi with internet access.**

Please perform this step in an ordinary **laptop terminal**. The following two lines go to the course folder, and then build the container and start it. The parts `HOST_UID` and `USER_HOME` give Docker your user ID and your home folder, which the container needs for sound in Assignment 5. Please copy and paste them and run them:

```bash
cd ~/turtlebot_docker
HOST_UID=$(id -u) USER_HOME=$HOME docker compose up -d --build
```

**Please be patient.** The first build downloads and compiles a lot of software, so it can take a long time, depending on the speed of the internet. Please do not close the terminal while it is running. When it is finished, you will see something like this at the end:

```text
 ✔ Container remote_pc_humble  Started
```

---

## Step 5: Open a Docker Terminal

**What you will learn:** You will learn how to start the container and how to open a terminal inside it. You will do this at the beginning of every work session, in this assignment and in the later ones.

Please perform this step in an ordinary **laptop terminal**. Please run the three commands below, one after the other.

The first command allows the container to open windows on the laptop's screen. It is needed again every time the laptop restarts. Please copy and paste the following command and run it:

```bash
xhost +local:root
```

The second command starts the container in the background. If the container is already running, running this command again does no harm. Please copy and paste the following command and run it:

```bash
cd ~/turtlebot_docker && HOST_UID=$(id -u) USER_HOME=$HOME docker compose up -d
```

The third command opens a terminal inside the container. Please copy and paste the following command and run it:

```bash
docker exec -it remote_pc_humble bash
```

Then you will see something like this. The `root@` at the beginning of the line shows that you are now inside the container:

```text
root@your-laptop-name:~/turtlebot3_ws#
```

**To open another Docker terminal,** please open a new terminal window and run only the third command again. The later steps use up to four Docker terminals at the same time.

The following command checks that ROS 2 is ready. Please copy and paste it and run it in the Docker terminal:

```bash
printenv | grep ROS
```

Then you will see several lines, which include these two:

```text
ROS_DISTRO=humble
ROS_DOMAIN_ID=30
```

---

## Step 6: Learn Where to Save Your Files

**What you will learn:** You will learn which files are kept and which files are lost when the container is removed. This prevents you from losing your work.

The container is temporary. When it is removed, everything that you created or installed inside it is lost, with one exception: the shared folder. This folder has two names:

- On the laptop, it is `~/turtlebot_docker/my_code`.
- Inside the container, it is `~/my_code`.

These are the same folder. A file that you save under one name appears immediately under the other name, and it is kept even if the container is removed. **Please save everything that you want to keep in this folder.**

When you are finished working for the day, you can remove the container with the following command. Please run it in an ordinary **laptop terminal**, and only after you have saved your files in the shared folder. You do not need to run it now.

```bash
cd ~/turtlebot_docker && docker compose down
```

The next time you work, please start again with Step 5.

---

## Step 7: Start the Simulator

**What you will learn:** You will start Gazebo, the program that simulates the robot and the room around it.

Please perform this step in **Docker terminal 1**. The following command opens Gazebo and places the robot in a room with nine round pillars. Please copy and paste it and run it:

```bash
ros2 launch turtlebot3_manipulation_gazebo gazebo.launch.py
```

Then you will see the Gazebo window with the robot and the pillars. The first start can take a minute or more. The terminal prints many lines, and near the end you will see something like this, which means that the robot is ready:

```text
[spawner_imu_broadcaster]: Configured and activated imu_broadcaster
```

Please keep this terminal running.

**If the window does not appear,** please check that you ran `xhost +local:root` in Step 5. **If the robot does not appear,** please stop the program with `Ctrl+C`, run `docker restart remote_pc_humble` in a laptop terminal, open a new Docker terminal, and try again.

---

## Step 8: Drive the Robot with the Keyboard

**What you will learn:** You will learn how to control a robot by hand, which is called teleoperation.

The simulator from Step 7 must still be running. Please open **Docker terminal 2**. The following command starts the servo node, a helper program that must run before you can control the robot's arm with the keyboard. Please copy and paste it and run it:

```bash
ros2 launch turtlebot3_manipulation_moveit_config servo.launch.py
```

The terminal prints many lines. A red line that says `No 3D sensor plugin(s) defined for octomap updates` is normal. Please keep this terminal running.

Please open **Docker terminal 3**. The following command starts the keyboard control program. Please copy and paste it and run it:

```bash
ros2 run turtlebot3_manipulation_teleop turtlebot3_manipulation_teleop
```

Then you will see this menu:

```text
Reading from keyboard
---------------------------
Joint Control Keys:
  1/q: Joint1 +/-
  2/w: Joint2 +/-
  3/e: Joint3 +/-
  4/r: Joint4 +/-
Use o|p to open/close the gripper.

Command Control Keys:
  i: Move up
  k: Move down
  l: Move right
  j: Move left
  space bar: Move stop
---------------------------
'ESC' to quit.
```

Please click on terminal 3 before you press any keys, because the program only receives keys while its terminal is selected. The keys for driving work like this:

| Key | What it does |
| --- | --- |
| `i` | Adds forward speed |
| `k` | Reduces forward speed. If you keep pressing it, the robot drives backward |
| `j` | Adds turning speed to the left |
| `l` | Adds turning speed to the right |
| Space bar | Stops the robot |

**The robot keeps moving after you release a key.** Each press changes the speed by a small amount, and the robot keeps that speed until you change it or press the space bar. For example, pressing `i` three times prints something like this:

```text
[servo_keyboard_input]: LINEAR VEL : 0.01
[servo_keyboard_input]: LINEAR VEL : 0.02
[servo_keyboard_input]: LINEAR VEL : 0.03
```

Please press `i` about ten times to see clear movement, and then press the space bar. Please practice until you can drive around a pillar without touching it.

---

## Step 9: Record Clip 1 (Driving the Robot)

**Recording required:** Please record this step as one continuous video without editing. Please name the clip `Assignment1_Group<number>_Clip1`, for example `Assignment1_Group2_Clip1`.

**What you will learn:** You will practice explaining how the robot is controlled.

**At the very beginning of the clip, please show the face of every team member and say each member's name.** Then please film the laptop screen, with the Gazebo window and terminal 3 both visible.

Please drive the robot **forward**, then **backward**, then turn it **left**, and then turn it **right**. Please press the space bar between the movements, and please say aloud which key you are pressing. The clip should be about one minute long.

When you are finished, please press `Esc` in terminal 3, and then stop the programs in terminals 1 and 2 with `Ctrl+C`.

---

## Step 10: Build a Map of the Room

**What you will learn:** You will learn how a robot builds a map of a room that it has not seen before. This is called SLAM (Simultaneous Localization and Mapping), because the robot finds its own position and draws the map at the same time. The robot measures the distance to the walls and pillars with a rotating laser sensor called a lidar.

This step uses four Docker terminals. Please start the programs in this order.

**Docker terminal 1:** Please start the simulator, and wait until the robot appears:

```bash
ros2 launch turtlebot3_manipulation_gazebo gazebo.launch.py
```

**Docker terminal 2:** The following command starts Cartographer, the program that builds the map. It also opens RViz, a window that shows what the robot knows about its surroundings:

```bash
ros2 launch turtlebot3_manipulation_cartographer cartographer.launch.py
```

Then you will see the RViz window with the first part of the map around the robot. Messages such as `Message Filter dropping message` in the terminal are normal.

**Docker terminal 3:** Please start the servo node:

```bash
ros2 launch turtlebot3_manipulation_moveit_config servo.launch.py
```

**Docker terminal 4:** Please start the keyboard control program:

```bash
ros2 run turtlebot3_manipulation_teleop turtlebot3_manipulation_teleop
```

Please drive the robot slowly through the whole room, using the keys from Step 8. Then you will see the map grow in RViz. White areas are free space, black lines are walls and pillars, and the remaining areas have not been seen yet. Please continue until the outer wall is closed and every pillar is visible. A complete map is important, because the robot uses it to drive by itself in Step 13.

**If the map becomes crooked or shows walls twice,** the robot was probably driving or turning too fast. Please stop all of the programs, and start this step again.

---

## Step 11: Save the Map

**What you will learn:** You will learn how to save the map to a file, so that you can use it later.

Please keep all of the programs from Step 10 running. Please press the space bar in terminal 4 to stop the robot. Then please open one more Docker terminal. The following command saves the map in your shared folder. Please copy and paste it and run it:

```bash
ros2 run nav2_map_server map_saver_cli -f ~/my_code/map
```

Then you will see something like this:

```text
[map_saver]: Saving map from 'map' topic to '/root/my_code/map' file
[map_io]: Received a 111 X 114 map @ 0.05 m/pix
[map_saver]: Map saved successfully
```

Yellow lines that begin with `[WARN]` and mention a default value are normal. The command creates two files: `map.pgm` is the picture of the map, and `map.yaml` describes its size and position.

**If you see `Failed to spin map subscription`,** the map was not received in time. Please check that Cartographer is still running in terminal 2, and run the command again.

---

## Step 12: Record Clip 2 (Building and Saving a Map)

**Recording required:** Please record this step as one continuous video without editing. Please name the clip `Assignment1_Group<number>_Clip2`, for example `Assignment1_Group2_Clip2`.

**What you will learn:** You will show that you can map a room from the beginning.

Please stop all of the programs, and start the four programs from Step 10 again. Please start filming when the first part of the map is visible in RViz. The film must show the Gazebo window and the RViz window at the same time.

Please drive the robot through the room while the map grows, and please explain aloud what the lidar sees. When the map is complete, please save it on camera with the command from Step 11. This replaces the map that you saved before, so please make sure that the new map is complete.

When you are finished, please stop all of the programs.

---

## Step 13: Let the Robot Drive by Itself

**What you will learn:** You will learn how a robot uses a map to plan a path and drive to a goal without your help. This is called navigation, and the program that does it is called Nav2 (Navigation2).

**Docker terminal 1:** Please start the simulator, and wait until the robot appears:

```bash
ros2 launch turtlebot3_manipulation_gazebo gazebo.launch.py
```

**Docker terminal 2:** The following command starts Nav2 with the map that you saved, and opens RViz. The words `use_sim_time` in the name mean that Nav2 follows the simulator's clock. Please copy and paste the command and run it:

```bash
ros2 launch turtlebot3_manipulation_navigation2 navigation2_use_sim_time.launch.py map_yaml_file:=$HOME/my_code/map.yaml
```

Then you will see your map in RViz. The keyboard control program is not needed in this step. **Please do not run it, because it would compete with Nav2 for control of the robot.**

**First, tell the robot where it is.** Nav2 does not know the robot's position on the map until you give it a first estimate. Until then, warnings such as `Please set the initial pose` are normal.

1. Please click the **2D Pose Estimate** button at the top of the RViz window.
2. Please find the robot's position on the map. The simulator always places the robot at the same spot, so this is the place where you started driving in Step 10. The Gazebo window shows you where that is.
3. Please press the mouse button at that position, drag the green arrow in the direction that the robot is facing, and release the button.

Then you will see the robot appear on the map, with colored areas around the walls and pillars. The colored dots from the lidar should lie on top of the black walls. If they do not match, please repeat these three actions.

**Then, give the robot a goal.**

1. Please click the **Nav2 Goal** button at the top of the RViz window.
2. Please press the mouse button at a free place on the map, drag the arrow in the direction that the robot should face when it arrives, and release the button.

Then you will see a line on the map, which is the planned path, and the robot starts to drive along it immediately. Please try a goal in an open area first, and then a goal on the other side of a pillar.

**If the robot does not move,** please check these points in order:

1. The command contains `navigation2_use_sim_time.launch.py`, and not `navigation2.launch.py`. The second file is for the real robot. In the simulator, it causes errors such as `Transform data too old`, and the robot never finishes its goal.
2. You have set the position with **2D Pose Estimate**.
3. The goal is in a white area of the map, and not close to a wall or a pillar.

---

## Step 14: Record Clip 3 (Navigation)

**Recording required:** Please record this step as one continuous video without editing. Please name the clip `Assignment1_Group<number>_Clip3`, for example `Assignment1_Group2_Clip3`.

**What you will learn:** You will practice explaining how a robot plans a path and follows it.

Please stop all of the programs, and start the two programs from Step 13 again. Please film the Gazebo window and the RViz window at the same time, and show the following:

1. Set the robot's position with **2D Pose Estimate**.
2. **Goal 1:** Send the robot to a place in an open area. Please wait until it arrives.
3. **Goal 2:** Send the robot to a place where it must drive around at least one pillar. Please wait until it arrives.

For each goal, please point out the planned path in RViz while the robot follows it. Please remember where you placed Goal 2, because you will use the same goal again in Step 16.

When you are finished, please stop all of the programs.

---

## Step 15: Change a Navigation Setting

**What you will learn:** You will learn that a robot's behavior depends on settings called parameters, and you will see the effect of changing one.

The parameter in this step is `inflation_radius`. It sets how far from a wall or a pillar, in meters, Nav2 still treats the space as less desirable to drive through. In RViz, you can see this space as the colored area around each obstacle.

**First, make your own copy of the settings file.** Please open a **Docker terminal**. The following two lines copy the file to your shared folder and allow you to edit it from the laptop. The original file stays unchanged, so you cannot break anything. Please copy and paste them and run them:

```bash
cp $(ros2 pkg prefix --share turtlebot3_manipulation_navigation2)/param/turtlebot3_use_sim_time.yaml ~/my_code/my_nav_params.yaml
chmod a+rw ~/my_code/my_nav_params.yaml
```

**Next, edit your copy.** Please open an ordinary **laptop terminal**. The following command opens the file in `nano`, a text editor that works inside the terminal. Please copy and paste it and run it:

```bash
nano ~/turtlebot_docker/my_code/my_nav_params.yaml
```

Please press `Ctrl+W`, type `inflation_radius`, and press `Enter` to find the setting. It appears **two times** in the file, so please press `Ctrl+W` and `Enter` again to find the second one. Both lines look like this:

```yaml
inflation_radius: 0.55
```

Please change the number in **both** places, and do not change the spaces at the beginning of the lines:

```yaml
inflation_radius: 1.0
```

Please press `Ctrl+O` and then `Enter` to save, and then `Ctrl+X` to leave the editor.

**Finally, run the navigation with your settings.** Please start the simulator in **Docker terminal 1**, as in Step 13. Then please run the following command in **Docker terminal 2**. It is the command from Step 13 with one addition, `params_file`, which tells Nav2 to use your copy of the settings:

```bash
ros2 launch turtlebot3_manipulation_navigation2 navigation2_use_sim_time.launch.py map_yaml_file:=$HOME/my_code/map.yaml params_file:=$HOME/my_code/my_nav_params.yaml
```

Please set the robot's position with **2D Pose Estimate**. Then you will see that the colored areas around the walls and pillars are wider than before. Please send the robot to the same Goal 2 as in Step 14, and compare the planned path and the robot's movement with what you saw before. The path may take a different route around the pillars.

**If Nav2 stops with an error,** the file probably contains a typing mistake. Please make a new copy with the two lines at the beginning of this step, and edit it again.

**Optional:** You may change a different parameter instead. The lists in [Additional Reading](#additional-reading) explain the most useful ones.

---

## Step 16: Record Clip 4 (The Effect of a Setting)

**Recording required:** Please record this step as one continuous video without editing. Please name the clip `Assignment1_Group<number>_Clip4`, for example `Assignment1_Group2_Clip4`.

**What you will learn:** You will practice describing an experiment: what you changed, what you expected, and what happened.

Please stop all of the programs, and start the two programs from Step 15 again. Please film the changed file first, and then the Gazebo window and the RViz window while the robot drives to Goal 2. While you film, please say the following aloud:

1. Which file and which parameter you changed.
2. The original value and the new value.
3. What changed in the robot's behavior, compared with Clip 3, and why you think it changed.

When you are finished, please stop all of the programs.

---

## Step 17: Final Check and Submission

**What you will learn:** You will confirm that you have everything that the assignment requires before you submit.

Please check that each of the following four clips exists, and please tick every box before you submit.

- [ ] **Clip 1** (`Assignment1_Group<number>_Clip1`) shows the faces and names of all team members, and the robot driving forward, backward, left, and right.
- [ ] **Clip 2** (`Assignment1_Group<number>_Clip2`) shows the map growing in RViz while the robot drives, and the command that saves the map.
- [ ] **Clip 3** (`Assignment1_Group<number>_Clip3`) shows the robot reaching two goals by itself, with the planned path visible, and Goal 2 is behind an obstacle.
- [ ] **Clip 4** (`Assignment1_Group<number>_Clip4`) shows the effect of the changed parameter, while the narrator names the file, the parameter, the old value, and the new value.

Please also confirm the following rules before you upload:

- [ ] Every clip is one continuous recording with no editing.
- [ ] Every clip shows the laptop screen clearly, with a team member narrating.
- [ ] Every clip is named with the convention `Assignment1_Group<number>_Clip<number>`.

To submit, please upload each clip to YouTube and set its visibility to **Unlisted**, using the clip name as the title. Then every team member must paste all four links into Canvas under **Assignment 1**, even if the team recorded the clips together. Please do not upload the raw video files to Canvas. Source code is **not** required for this assignment.

**Please keep the container.** The later assignments use the same container and the same `my_code` folder.

---

## Additional Reading

Everything in this section is optional.

### Useful Links

- The official ROS 2 Humble tutorials: <https://docs.ros.org/en/humble/Tutorials.html>
- A video overview of the tasks in this assignment. It uses older software versions: <https://www.youtube.com/watch?v=8w3xhG1GPdo>
- The ROBOTIS manual that this assignment is based on. Please select **Humble** at the top of each page:
  - Computer setup: <https://emanual.robotis.com/docs/en/platform/turtlebot3/quick-start/#pc-setup>
  - Simulation with the robot arm: <https://emanual.robotis.com/docs/en/platform/turtlebot3/manipulation/#simulation>
  - SLAM: <https://emanual.robotis.com/docs/en/platform/turtlebot3/slam/>
  - Navigation: <https://emanual.robotis.com/docs/en/platform/turtlebot3/navigation/>

The SLAM and Navigation pages describe the TurtleBot3 without the arm, so some commands and file names there are different.

### More About the Docker Container

**Pausing instead of removing.** `docker compose stop` and `docker compose start` pause and continue the container without losing the files inside it. For this course, we recommend `docker compose down`, because a fresh start also clears problems in the simulator.

**Resetting the container.** If the simulator behaves strangely, for example if RViz does not receive data from Gazebo, please run the following lines in a laptop terminal. They remove the container and build it again. Your files in `my_code` are kept.

```bash
cd ~/turtlebot_docker
docker compose down
HOST_UID=$(id -u) USER_HOME=$HOME docker compose up -d --build
```

**Installing more software permanently.** Software that you install inside a running container is lost when the container is removed. To keep it, please add the installation command, for example `RUN pip3 install scipy`, to `~/turtlebot_docker/Dockerfile` before the last line. Then please run the three lines above.

### SLAM Parameters

If you would like to change a SLAM parameter, the settings are in the file `turtlebot3_2d.lua`. Please open a Docker terminal and run the following lines. The second line opens the file in `vim`. Please press `i` to start typing, and when you are finished, press `Esc`, type `:wq`, and press `Enter`.

```bash
cd ~/turtlebot3_ws/install/turtlebot3_manipulation_cartographer/share/turtlebot3_manipulation_cartographer/config
vim turtlebot3_2d.lua
```

Then please run Step 10 again to see the effect. Some changes can stop SLAM from working, so please write down the original value first. Removing the container also restores the original file.

* `MAP_BUILDER.use_trajectory_builder_2d`
    * This option sets the type of SLAM.

* `TRAJECTORY_BUILDER_2D.min_range`
    * This option sets the minimum usable range of the lidar sensor.

* `TRAJECTORY_BUILDER_2D.max_range`
    * This option sets the maximum usable range of the lidar sensor.

* `TRAJECTORY_BUILDER_2D.missing_data_ray_length`
    * In 2D, Cartographer replaces ranges further than `max_range` with this value.

* `TRAJECTORY_BUILDER_2D.use_imu_data`
    * If you use 2D SLAM, range data can be handled in real-time without an additional source of information, so you can choose whether you’d like Cartographer to use an IMU or not.

* `TRAJECTORY_BUILDER_2D.use_online_correlative_scan_matching`
    * **Local SLAM:** The `RealTimeCorrelativeScanMatcher` can be toggled depending on the reliability of the sensor.

* `TRAJECTORY_BUILDER_2D.motion_filter.max_angle_radians`
    * **Local SLAM:** To avoid inserting too many scans per submap, a scan is dropped if the motion does not exceed a certain angle.

* `POSE_GRAPH.optimize_every_n_nodes`
    * **Global SLAM:** Setting this to `0` is a handy way to disable global SLAM and concentrate on the behavior of local SLAM.

* `POSE_GRAPH.constraint_builder.min_score`
    * **Global SLAM:** Threshold for the scan match score below which a match is not considered. Low scores indicate that the scan and map do not look similar.

* `POSE_GRAPH.constraint_builder.global_localization_min_score`
    * **Global SLAM:** Threshold below which global localizations are not trusted.

### Navigation Parameters

These parameters are in the copy of the settings file that you made in Step 15, `my_nav_params.yaml`. Some changes can stop the navigation from working. The ROBOTIS page about these parameters is <https://emanual.robotis.com/docs/en/platform/turtlebot3/navigation/#navigation>.

#### Costmap Parameters

* `inflation_layer.inflation_radius`
  * This parameter creates an inflation area around the obstacle. The path is planned so that it does not cross this area. It is safe to set this larger than the robot radius. For more information, please refer to the `costmap_2d` wiki.

* `inflation_layer.cost_scaling_factor`
  * This is an inverse proportional factor multiplied by the value of the costmap. If this parameter is increased, the costmap value decreases.
  * The optimal path for the robot to pass through obstacles is to take a median path between them. Setting a smaller value for this parameter will create a path farther from the obstacles.

#### dwb_controller

* `max_vel_x`
  * Sets the maximum value of translational velocity.

* `min_vel_x`
  * Sets the minimum value of translational velocity. If set negative, the robot can move backwards.

* `max_vel_y`
  * The maximum y velocity for the robot in m/s.

* `min_vel_y`
  * The minimum y velocity for the robot in m/s.

* `max_vel_theta`
  * Actual value of the maximum rotational velocity. The robot cannot be faster than this.

* `min_speed_theta`
  * Actual value of the minimum rotational speed. The robot cannot be slower than this.

* `max_speed_xy`
  * The absolute value of the maximum translational velocity for the robot in m/s.

* `min_speed_xy`
  * The absolute value of the minimum translational velocity for the robot in m/s.

* `acc_lim_x`
  * The x acceleration limit of the robot in m/s².

* `acc_lim_y`
  * The y acceleration limit of the robot in m/s².

* `acc_lim_theta`
  * The rotational acceleration limit of the robot in rad/s².

* `decel_lim_x`
  * The deceleration limit of the robot in the x direction in m/s².

* `decel_lim_y`
  * The deceleration limit of the robot in the y direction in m/s².

* `decel_lim_theta`
  * The deceleration limit of the robot in the theta direction in rad/s².

* `xy_goal_tolerance`
  * The x,y distance allowed when the robot reaches its goal pose.

* `yaw_goal_tolerance`
  * The yaw angle allowed when the robot reaches its goal pose.

* `transform_tolerance`
  * Allows latency for tf messages.

* `sim_time`
  * Sets the forward simulation time in seconds.
  * Setting this too small makes it difficult for the robot to pass narrow spaces, while a large value limits dynamic turns. *You can observe the differences in the length of the yellow line in the simulation path.*

---

## Appendix (Optional): Using Your Own Computer

You may use your own computer for the simulator and for controlling the real robot. This can be helpful, because the time with the laptops in the robot room is limited.

**Please note:** We cannot help you fix problems on your own computer. Please choose this option only if you are comfortable with solving software problems by yourself.

**What your computer needs:**

- A 64-bit Intel or AMD (x86) processor, and Ubuntu 24.04. Other operating systems, WSL2, and virtual machines are not tested.
- A relatively modern Nvidia graphics card.
- A microphone and a speaker, which you will need for Assignment 5.

Please run all of the following commands in an ordinary terminal on your computer.

1. **Install Ubuntu 24.04 LTS (64bit, Desktop)**. We recommend not using WSL2 or any other virtualization.

<https://ubuntu.com/download/desktop>

2. **Install essential software on your Host PC**:

```bash
sudo apt -y install vim
sudo apt -y install net-tools
sudo apt -y install openssh-server
sudo apt -y install curl
```

3. **Set up Network**:

Please add two WiFi connections: your internet connection, for example TXST-Bobcats, and `small_blue_wifi`, the robot's private network, which you will need from Assignment 2 onwards.

4. **Update Ubuntu software for the Host PC**:

```bash
sudo apt-get update
sudo apt-get upgrade
```

The next steps install Docker from its official repository. They follow this page:
<https://docs.docker.com/engine/install/ubuntu/>

5. **Remove conflicting packages (if any):**

```bash
sudo apt-get remove docker docker-engine docker.io containerd runc
```

6. **Set up the repository:**

```bash
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

7. **Add the repository to Apt sources:**

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

8. **Install Docker packages:**

```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

9. **Manage Docker as a non-root user:**
To avoid typing `sudo` for every Docker command, add your user to the Docker group:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

10. **Verify Installation:** If you are getting permission errors, you might need to reboot your computer after adding your user to the Docker group. Alternatively, for a temporary solution, you can add sudo in front of all the commands for Docker.

```bash
docker run hello-world
```

11. **Configure the repository for NVIDIA Container Toolkit:**
To allow the Docker container to access your GPU (essential for Gazebo simulation and AI tasks), you must install the NVIDIA Container Toolkit.

```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
  && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
```

12. **Install the NVIDIA toolkit:**
```bash
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
```

13. **Configure Docker runtime and restart:**
```bash
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

14. **Clone the course Docker repository:**

```bash
mkdir -p ~/turtlebot_docker
cd ~/turtlebot_docker
mkdir -p my_code
git clone https://github.com/MSIChowdhury/Robotics_Assignment_1.git
cp Robotics_Assignment_1/Dockerfile Dockerfile
cp Robotics_Assignment_1/docker-compose.yml docker-compose.yml
```

15. **Build and Start the Container:**
We have provided a `docker-compose.yml` file that automates the build process and sets up the necessary volume mappings (shared folders) and display settings.
```bash
cd ~/turtlebot_docker
HOST_UID=$(id -u) USER_HOME=$HOME docker compose up -d --build
```

*Note: This process may take a long time depending on your internet speed as it downloads ROS 2 Humble and builds the simulation packages.*

16. **Enable GUI Permissions:**
Since the simulation runs inside Docker but displays on your host screen, you need to allow local connections to the X server:
```bash
xhost +local:root
```
*You may need to run this command again if you restart your computer.*

When the container is running, please continue with [Step 5](#step-5-open-a-docker-terminal).

---

## Change Log

- **v2.0:** Rewritten as numbered steps. Navigation in the simulator now uses the simulator's clock, and maps are saved in the shared folder.
- **v1.1:** Added how to reset the Docker container, and updated the Nav2 instructions.
- **v1.0:** Added support for the latest Nvidia GPUs, and moved the Docker environment to Ubuntu 22.04 and ROS 2 Humble.

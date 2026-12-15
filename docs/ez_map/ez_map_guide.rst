EZ-Map Guide
============

This guide follows EZ-Map in the order you use it: connect to the robot, choose your robot model, get to know the screen, set up the sensors and wheels, then drive, map, create routes and automate the robot.

.. note::

   The screenshots on this page come from the EZ-Map simulator, so the map is a simple test room.
   On a real robot the map shows your own surroundings, and the camera window shows the robot's live video.

Connecting to EZ-Map
####################

To start using EZ-Map, first connect to the robot.
See :doc:`../driving/connecting` for details.
Write down the robot's IP, since you will use it to open EZ-Map.

.. note::

   EZ-Map works on phones, tablets and computers.
   Phones and tablets are the most convenient, since you can walk next to the robot while you control it.
   Any device with a modern browser works.

EZ-Map is available on the following address:

.. code-block:: bash

    http://<ROBOT-IP>/

Alternatively, you can use the robot's hostname (where ``XXXX`` is your robot's unique ID):

.. code-block:: bash

    http://ubiquityrobotXXXX.local/

.. note::

   This ``ROBOT-IP`` is the same IP that you used to connect to the robot.
   The hostname may or may not work, depending on your network's DNS or mDNS configuration.

.. danger::

   **CHECK YOUR BROWSER ADDRESS BAR!**

   Modern browsers (like Chrome or Safari) often switch to an ``https://`` connection automatically.
   EZ-Map **requires** ``http://``. If the page does not load, or you see a "Connection Refused" error, change ``https://`` back to ``http://`` in the address bar.

.. warning::

   If you are connected to the robot's own Wi-Fi, you will **not** have internet access.
   If your phone also has mobile data turned on, turn it off while using EZ-Map, because phones do not send traffic through a Wi-Fi network without internet by default.
   To use the robot and the internet at the same time, connect the robot to your local network instead.

   See :doc:`../driving/connecting` for details.

.. tip::

   If the robot loses your local Wi-Fi and can't reconnect after 3 attempts, it switches back to its own Wi-Fi (``UbiquityRobotXXXX``).
   If EZ-Map stops responding on your local network, connect to the robot's Wi-Fi and open ``http://192.168.0.1/``.

Choosing your robot
###################

The first time EZ-Map opens on a robot that has no robot model set yet, it asks which robot it is.
Pick your model: **Magni Gen 6 Mini** or **Magni Gen 6 Midi** (**Magni Gen 6 Maxi** and **Robotractor** are coming soon).

.. image:: /_static/ez_map/v2/welcome.png
   :alt: EZ-Map - choose your robot
   :align: center
   :width: 700px

|

The choice is saved on the robot, in ``/etc/ubiquity/robot.yaml``, so every phone or computer that opens EZ-Map sees the same robot.
It sets the robot drawn on the map and in the calibration preview, and the wheel settings that the robot software uses.

To change it later, open **Settings → Robot** and pick another model.
If EZ-Map then shows **Restart stack to apply**, restart the robot software in **Settings → Power → Restart Stack**.

.. image:: /_static/ez_map/v2/robot_model.png
   :alt: EZ-Map - change the robot model
   :align: center
   :width: 500px

|

The interface
#############

EZ-Map opens on the map of the robot's surroundings.
On a computer or tablet, the buttons are on both sides of the screen:

.. image:: /_static/ez_map/v2/overview_desktop.png
   :alt: EZ-Map on a computer screen
   :align: center
   :width: 800px

|

- **Left side:** Battery, Calibrate, Camera, Snapshot, and Keyboard (or Joystick on touch screens).
- **Right side:** Video View, Settings, Rosbag, Defaults and Firmware (the firmware updater, coming soon).
- **Top left:** the status bar. It shows whether EZ-Map is connected, whether the system is OK, whether the map is saved, and whether the robot is mapping or localizing.
- **Top right, next to the map:** the Map, Routes and Triggers buttons.
- **Bottom:** the route controls in the middle, and the zoom buttons on the right (zoom in, zoom out, fit the whole map, center on the robot).

On a phone held upright, the same buttons move to a bar at the bottom of the screen:

.. image:: /_static/ez_map/v2/overview_phone.png
   :alt: EZ-Map on a phone in portrait mode
   :align: center
   :width: 300px

|

Status and system details
-------------------------

Press the status bar to open the system details: motors, LiDAR, odometry, localization, map size, unsaved map changes, camera, and the robot's CPU and memory use.
A green dot means that part is working; yellow and red point to what needs attention.

.. image:: /_static/ez_map/v2/status_details.png
   :alt: EZ-Map - system details
   :align: center
   :width: 450px

|

.. note::

   If the map stays empty after start-up, open the system details.
   They show what is missing, for example no data from the motors (the motor controller is not running yet) or no LiDAR points (the LiDAR is disconnected or not configured).
   Wait a minute after the robot boots, or move the robot a little so the LiDAR can collect data for the first map.

Battery
-------

The Battery button shows the charge level. Press it to see the charge and the battery voltage.

.. image:: /_static/ez_map/v2/battery.png
   :alt: EZ-Map - battery details
   :align: center
   :width: 400px

|

If it shows "No battery data from the motor controller yet", the motor controller has not connected.
Wait a few seconds. If it stays like this for more than a minute or two, something is wrong with the motor control.

.. warning::

   Lead acid batteries should not be deep-cycled, for the best lifetime.
   Keep them between 50 and 100%; below that, voltage drops can cause system issues.

   See :doc:`../requirements/batteries` for details.

Initial setup
#############

.. important::

   Do this at least once on every robot, the first time you use the LiDAR, and again after flashing a fresh image.
   The robot keeps the settings on every boot after that.

Sensor positions
----------------

Press **Calibrate** to tell EZ-Map where the sensors are mounted on the robot.
There is a tab for each sensor (LiDAR, Camera and GPS), and one for the wheels (see `Wheel calibration`_).
For each one, set the offset from the center of the robot (forward, left, up, in meters) and its rotation (roll, pitch, yaw).
The preview shows the sensor on the robot from the top and from the side, and the map updates live while you change the values.

.. image:: /_static/ez_map/v2/calibration.png
   :alt: EZ-Map - sensor calibration
   :align: center
   :width: 600px

|

Press **Save** to store the values. The robot software restarts to apply them, which takes a short while.
**Revert** goes back to the saved values.

.. important::

   This step is essential: with wrong sensor positions, the map and the robot's position on it will be wrong.

Wheel calibration
-----------------

If the robot drives a little too far or too short, curves when it should drive straight, or turns too much or too little, calibrate its wheels.
Press **Calibrate** and open the **Wheels** tab.
It shows the robot model, its number of wheels, and the wheel settings:

- **Wheel radius** and **Track width** (the distance between the left and right wheels).
- **Left wheel radius** and **Right wheel radius**: small corrections (around 1.0) for a robot that curves when it should drive straight.
  On robots with several motor boards, there is a pair for each board.

You can change the values by hand, but the easiest way is the test drive below it.

.. image:: /_static/ez_map/v2/wheels_calibration.png
   :alt: EZ-Map - wheel calibration
   :align: center
   :width: 550px

|

Clear a space in front of the robot and make a mark on the floor at a point on the robot, for example the front edge.

1. **Drive straight:** set the distance (2 m by default, up to 5 m) and press **Start**.
   The robot drives slowly forward and stops by itself.
   Measure how far it really drove from your mark, and how far it ended up to the side (+ left, − right), and enter both.
2. **Turn in place:** set the number of turns (1 to 10) and the direction, and press **Start**.
   When the robot stops, enter how many degrees it is past your mark (+) or short of it (−).

.. image:: /_static/ez_map/v2/wheels_test_drive.png
   :alt: EZ-Map - test drive result
   :align: center
   :width: 550px

|

After each test, EZ-Map shows the corrected values. Press **Use these values**, then:

- **Apply** on Gen 6 robots. The values go straight to the motor board; keep the robot powered on for about 6 seconds while it stores them.
- **Save & Restart** on Gen 5 robots. The robot software restarts to use them.

Do the straight test first and use its values, then the turn test.
The longer the run, the smaller the effect of measuring errors, so use 2 to 3 m if you have the space.

.. note::

   On robots with several motor boards (4WD and 6WD), turning in place is dominated by the tyres sliding sideways, so it can't calibrate the track width.
   There, use only the straight test and keep the measured track width.

.. warning::

   Stay next to the robot during a test drive. It stops by itself for obstacles in front of it (when the LiDAR is working), when the E-Stop is pressed, and when EZ-Map is closed or loses the connection, and **Stop** ends the test at any time.

Safety
######

Before you drive the robot, know how it stops and how you stop it.

Emergency stop (E-Stop)
-----------------------

When the E-Stop button on the robot is pressed, the motors lose power, and EZ-Map shows a red banner and **E-Stop pressed** in the status bar.

.. image:: /_static/ez_map/v2/estop_banner.png
   :alt: EZ-Map - E-Stop warning
   :align: center
   :width: 800px

|

To drive again, release the E-Stop button: on most robot models, turn it until it pops out.
EZ-Map confirms when the robot can drive again.

Collision stops
---------------

The robot stops by itself when there is an obstacle in its way, and EZ-Map shows why it stopped.
From there you can close the message, steer around the obstacle by hand (**Manual obstacle avoid**), or stop the route (**Stop robot and close**).

Driving the robot
#################

On a computer, the Keyboard panel opens on the map.
Drive with the keys shown on the buttons, or click the buttons:

- **Gaming** layout: ``W`` forward, ``X`` backward, ``A`` / ``D`` turn, ``Q`` / ``E`` / ``Y`` / ``C`` diagonals, ``S`` stop.
- **Teleop** layout: ``I`` forward, ``,`` backward, ``J`` / ``L`` turn, ``U`` / ``O`` / ``M`` / ``.`` diagonals, ``K`` stop.
- The arrow keys and the space bar (stop) work in both layouts.

The **Linear** and **Angular** sliders set the driving and turning speed.
Hide the panel with the **–** button, and bring it back with **Keyboard** on the left side.

On phones and tablets, a joystick appears instead.
Drag the joystick in the direction you want to drive; the slider under it sets the speed.
Hide it with **–**, and bring it back with **Joystick**.

.. image:: /_static/ez_map/v2/overview_phone_landscape.png
   :alt: EZ-Map joystick on a phone in landscape mode
   :align: center
   :width: 600px

|

Both the keyboard panel and the joystick can be dragged anywhere on the screen.

See :doc:`../driving/ez_map_simple_drive` for a short driving walkthrough.

Camera
######

- **Camera** opens a small camera window over the map. Drag it anywhere on the screen; double-click it to put it back in its corner.
  The gear in its title bar opens the camera settings.
- **Video View** shows the camera full screen. Press it again to go back to the map.
- **Snapshot** saves a picture from the camera to your device.

In **Settings → Camera** you can pick the image topic and rotate the video by 0°, 90°, 180° or 270°.
The rotation is stored on the robot, so every device sees the video the same way.

Mapping
#######

Map menu
--------

Press **Map** to open the map menu.

.. image:: /_static/ez_map/v2/map_menu.png
   :alt: EZ-Map - map menu
   :align: center
   :width: 400px

|

The robot's mapping software works in two modes, which you switch at the top of the menu:

1. **Mapping** (SLAM, Simultaneous Localization and Mapping): the robot builds or extends a map of its surroundings while tracking where it is on that map.
   Use it in a new place, or to extend an existing map.

2. **Localize**: the robot uses a fixed, saved map, and only works out where it is by matching what the LiDAR sees to the map.
   Loading a saved map switches to this mode automatically, so the map stays as it is.

The status bar always shows the current mode.

Saving and loading maps
-----------------------

**Save map…** saves the current map. Type a new name, or pick an existing map to overwrite it.

.. image:: /_static/ez_map/v2/save_map.png
   :alt: EZ-Map - save map
   :align: center
   :width: 550px

|

.. warning::

   Maps are not saved automatically.
   While the map has unsaved changes, the status bar shows **Unsaved map**. Save it again to keep the changes.

**Load map…** lists the saved maps. Select one and press **Load selected**.
The routes of that map are loaded with it.

.. image:: /_static/ez_map/v2/load_map.png
   :alt: EZ-Map - load map
   :align: center
   :width: 550px

|

**New map** starts a new, empty map in mapping mode from where the robot is now.
Saved maps stay on the robot, and you can load them again any time; unsaved changes to the current map are lost.

Landmarks
---------

The mapping software also uses landmarks to locate the robot more accurately.
Landmarks are ArUco markers: print them and place them where the camera can see them.
Once a marker is detected accurately enough, it is added to the map and shown on it like this:

.. image:: /_static/ez_map/landmark.png
   :alt: EZ-Map - marker on the map
   :align: center
   :width: 100px

|

The small dots around the robot show where the software thinks the robot could be; the closer together they are, the more certain it is.

.. note::

   For correct marker positions, the camera position must be set in **Calibrate** (see `Initial setup`_).

Localizing on a loaded map
--------------------------

When you load a map, the robot may not be where it was when the map was made, so it can appear in the wrong place.
The red dots are what the LiDAR sees right now; when the robot is placed correctly, they line up with the black walls of the map.

To give the robot a good starting point:

1. Press on the robot on the map and drag it to where it really is, then release.
2. Point in the direction the robot is facing, then tap (or click) to set it.

When the red dots roughly line up with the walls, the robot will lock onto the map as soon as it starts moving.

Routes
######

Press **Routes** to open route management, where you create, select and delete routes.

.. image:: /_static/ez_map/v2/routes_menu.png
   :alt: EZ-Map - route management
   :align: center
   :width: 600px

|

.. note::

   Routes belong to a map and are saved and loaded together with it.
   If the map isn't saved, route changes are lost when the robot shuts down.

Creating a route
----------------

Press **New route**, enter a name, and press **Create**.
(If the map has no routes yet, double-tapping the map also starts a new one.)
Then edit the route on the map:

- **Double-tap** (or double-click) an empty spot to add a goal at the end of the route.
- **Double-tap a line** between two goals to insert a goal there.
- **Double-tap a goal** to delete it.
- **Drag a goal** to move it.
- **Undo**, above the route controls, takes back the last change.

The arrows on the goals show the direction the robot drives.
Routes that are not selected are shown greyed out.

.. image:: /_static/ez_map/v2/route_goals.png
   :alt: EZ-Map - route with goals
   :align: center
   :width: 550px

|

.. tip::

   To stop goals from being moved by accident, especially on small screens, turn on **Lock goal movement** in route management (or **Goal lock** in **Settings → Navigation**).
   Turn it off again to edit the route.

Driving a route
---------------

The route controls at the bottom of the screen show the selected route and its state.

- **Play** drives the route forward, in the direction of the arrows.
- **Rewind** drives the route backward.

The robot first goes to the nearest goal, then follows the route to the last goal and stops there, unless the route is a loop.
While the robot drives, the button turns into a red **stop** button; press it to stop the robot and cancel the route.

.. image:: /_static/ez_map/v2/route_driving.png
   :alt: EZ-Map - robot driving a route
   :align: center
   :width: 550px

|

Goal actions
------------

Each goal can have actions that the robot runs when it reaches it.
Press and hold a goal for about a second to open its actions, then press **Add action**.

.. image:: /_static/ez_map/v2/goal_actions.png
   :alt: EZ-Map - goal actions
   :align: center
   :width: 550px

|

The robot runs the actions one after another:

- **Wait for Continue:** stops until someone presses **Continue** on the banner that appears in EZ-Map.
- **Wait:** waits the given number of seconds.
- **Rotate:** turns to face forward, left, right or backwards.
- **Set Speed:** sets the driving speed (m/s) from this goal on.
- **Run Bash Command:** runs a command on the robot, for example your own script, or sends data to other parts of the system.
- **Drive - Forwards / Drive - Backwards:** starts a route (this one or another) in that direction.

In the example above, the robot waits 5 seconds at the goal, then continues at 0.3 m/s.
Goals with actions get a different icon on the map.

Looping
-------

There are two ways to make the robot drive continuously:

1. **Closed loop:** drag the last goal onto the first one (the route needs at least three goals); it snaps into place.
   The route turns purple, and the route controls show **loop**.
   The robot then drives the route until you stop it.

   .. image:: /_static/ez_map/v2/route_loop.png
      :alt: EZ-Map - looped route
      :align: center
      :width: 550px

   |

   .. note::

      In a closed loop, the first and last goal are the same goal, so only the first goal's actions run there.

2. **Ping-pong:** give the last goal the action **Drive - Backwards** and the first goal **Drive - Forwards**.
   The robot drives the route forward, back to the start, and forward again.
   Leave out the first goal's action for a single there-and-back trip.
   You can also start other routes from these actions to chain several routes together.

Grid driving routes
-------------------

A grid driving route covers an area in parallel lanes, for example to cover a whole room.
In route management, press **New grid driving route**, then double-tap the corners of the area on the map (at least three), or choose **Cover whole map**, and press **Generate route**.
Grid driving routes are marked **GD** in the route list.

The lane spacing, the distance kept from walls and the routing algorithm are set in **Settings → Navigation → Grid driving defaults**.

T-junction collision check
--------------------------

When the robot turns right on a marker, it also stops if something is on its left, since another robot could be coming from the main route.
In corridors that turn right, the wall on the left can trigger this check.
Turn it off in **Settings → Navigation → T-Junction collision check**. The setting is kept after a reboot.

Automation
##########

EZ-Map can start the robot's work by itself: load a map and select a route when the robot boots, and run actions when a condition is met.

Map and navigation defaults
---------------------------

Press **Defaults** to choose what the robot loads when it boots:

- **Load a map on startup:** turn on to load a map and start localization when the robot boots.
- **Startup map:** a saved map, or **Last used map** (the map the robot was using when it shut down).
- **Default route:** the route that is selected after a boot.
- **Initial pose:** **Where it stopped** (the robot saves its position every few seconds while it drives) or **Fixed pose** on the startup map.
  For a fixed pose, **Use robot's current pose** fills in the position from where the robot is now.

.. image:: /_static/ez_map/v2/map_defaults.png
   :alt: EZ-Map - map and navigation defaults
   :align: center
   :width: 550px

|

Initialization triggers
-----------------------

Press **Triggers** to set up actions that run by themselves when a condition is met, instead of when the robot reaches a goal.

.. image:: /_static/ez_map/v2/triggers.png
   :alt: EZ-Map - initialization triggers
   :align: center
   :width: 600px

|

Press **Add new trigger**, then choose when it runs:

- **Battery** more than / less than a percentage.
- **Detected AR marker** with a given marker ID.

Then add the actions it runs, in order: **Map - Load**, **Drive - Forwards**, **Drive - Backwards**, **Drive - Stop**, **Wait**, **Set Speed** and **Run Bash Command**.
Each trigger runs at most once every 30 seconds.
The switch at the top turns all triggers on or off, so you can keep the list without running it.

Some examples:

- When the battery drops below 60%, stop driving the route.
- When the robot sees marker 23, load a saved map and start a route. You can then drive the robot into a room by hand, and once it sees the marker it takes over and runs the route by itself.

.. note::

   Triggers and actions run on the robot, so they keep working when the browser is closed.

.. note::

   The robot does **not** find its position on a loaded map by itself.
   Start it near the map's starting point, or set its position as described in `Localizing on a loaded map`_.

Recording data (Rosbag)
#######################

Press **Rosbag** to record the robot's data (ROS topics) to a bag file on the robot.
Choose the topics (or **Defaults**, **All**, **None**), optionally give the recording a name, and press record.
While recording, the Rosbag button shows the elapsed time.
Under **Recorded bags** you can download recordings to your device or delete them.

.. image:: /_static/ez_map/v2/rosbag.png
   :alt: EZ-Map - rosbag recording
   :align: center
   :width: 550px

|

Settings
########

Press **Settings** for all configuration in one place:

- **Robot:** the robot model (see `Choosing your robot`_).
- **Navigation:** goal lock, the T-junction collision check, and the grid driving defaults.
- **Startup:** the map and navigation defaults (see `Map and navigation defaults`_).
- **Camera:** image topic, video rotation and stream quality.
- **Sensors:** calibration of the sensors and wheels (see `Initial setup`_).
- **Features:** turn parts of EZ-Map on or off.
- **Power:** **Restart Stack** (restarts the robot software), **Reboot** and **Power off**.

.. image:: /_static/ez_map/v2/settings.png
   :alt: EZ-Map - settings
   :align: center
   :width: 550px

|

.. important::

   Rebooting or powering off the robot is not instant. It takes about a minute after you press the button.

Updating EZ-Map
###############

EZ-Map and the rest of the robot software come from the Ubiquity Robotics package repository.
To update them, connect the robot to a network with internet access (see :doc:`../driving/connecting`), SSH into it, and run:

.. code-block:: bash

    sudo apt update
    sudo apt upgrade

When the update finishes, reload EZ-Map in your browser.

After flashing a fresh SD card, give the robot access to the repository once, with the user and token you received with your robot:

.. code-block:: bash

    sudo ubiquity-apt-activate --user <USER> --token <TOKEN>
    sudo apt upgrade

.. note::

   If you lost your user or token, contact support@ubiquityrobotics.com for a new one.

Next Steps
##########

To contribute to EZ-Map or customize it for your own setup, reach out to us at `Ubiquity Robotics support <support@ubiquityrobotics.com>`_.

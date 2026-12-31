Setting up your Workstation
===========================


.. important::

    This documentation assumes you are setting up a workstation for our **newest generation**, the **Magni Gen 6 robots**, built on **ROS 2**.

    To set up a workstation for **older generation robots** built on **ROS**, please refer to our `Legacy Documentation <https://learn.ubiquityrobotics.com/noetic_quick_start_workstation>`_.


What is a Workstation?
######################

A **workstation** is a computer (desktop, laptop, or virtual machine) set up to connect and interact with our robots.
It runs the same operating system as the robot, allowing you to:

- Monitor ROS 2 topics and system status.
- Visualize sensor data and robot perception (e.g. using `RViz`).
- Send commands to the robot.
- Offload heavy data processing to more powerful hardware.
- Run tools such as `rqt_plot` for PID tuning or `image_view` for camera streams.
- Launch simulations (:doc:`./simulation`).

In short, the workstation is your main interface for programming, debugging, and testing robotic applications.

Requirements for a Workstation
##############################

.. note::

    **Using Windows or macOS?** You don't need this setup to connect to the robot and drive it. SSH and EZ-Map work from any operating system, see :doc:`../driving/connecting`.
    You need Ubuntu only to run ROS 2 tools, such as RViz or the simulation, on your own computer. You can run it in a :ref:`virtual machine <virtual_machine>`, or use :ref:`Docker <docker_setup>` for the terminal tools.

To run ROS 2 tools on your own computer, a ROS 2-compatible workstation is required. We recommend:

- **Operating System**: Ubuntu 24.04 LTS
- **ROS 2 Distribution**: Jazzy (officially supported)

Other ROS 2 versions may work with adjustments, but only Jazzy is guaranteed to function out of the box with our robots.

Setting up the Desktop Workstation
##################################

.. note:: 

    This section assumes that you are already following the **Requirements for a Workstation** section.

We will not cover how to install Ubuntu 24.04 itself, since there are many good guides available.
Instead, here are some useful resources:

- `Download Ubuntu 24.04 Desktop <https://releases.ubuntu.com/24.04/>`_ (choose the **Desktop image**)
- `Installation Guide for Ubuntu 24.04 <https://onlinux.systems/guides/20240925_ubuntu-2404-installation-guide/>`_


Once Ubuntu 24.04 is installed and configured, you can proceed with setting up **ROS 2 Jazzy**.
We recommend following the official ROS 2 installation guide:

- `ROS 2 Jazzy Installation Guide <https://docs.ros.org/en/jazzy/Installation.html>`_

This will walk you through the step-by-step installation process.


.. _virtual_machine:

Setting up a Virtual Machine
############################

A virtual machine runs Ubuntu 24.04 in a window on your Windows, macOS or Linux computer, without changing your existing system.
If your computer already runs Ubuntu 24.04, you don't need one.

Your computer should have:

- At least 16 GB of memory, so that 8 GB can go to the virtual machine
- At least 50 GB of free disk space

.. important::

    Set everything up **while you have internet access**. You will not have it while connected to the robot's Wi-Fi.

Step 1: Create the Virtual Machine
----------------------------------

Select the operating system of your computer:

.. tab-set::
    :sync-group: os

    .. tab-item:: Windows
        :sync: windows

        1. Download `VirtualBox <https://www.virtualbox.org/wiki/Downloads>`__ for **Windows hosts** and install it.
        2. Download the **Desktop image** (``amd64``) from the `Ubuntu 24.04 page <https://releases.ubuntu.com/24.04/>`__.
        3. Open VirtualBox and click **New**. Enter a name and select the downloaded Ubuntu file as the **ISO image**.
        4. Turn **off** the unattended installation. Otherwise your Ubuntu user may not be allowed to use ``sudo``.
        5. Set the memory to **8192 MB**, the processors to **4** (or half of what your computer has) and the disk size to **40 GB**.
        6. Finish the wizard and click **Start**.

        .. note::

            If VirtualBox reports that VT-x or AMD-V is not available or is disabled, enable virtualization in your computer's BIOS/UEFI settings.

    .. tab-item:: macOS
        :sync: macos

        Open the Apple menu and select **About This Mac** to see which chip you have.

        **Apple Silicon (M1 or newer)**

        1. Download `UTM <https://mac.getutm.app>`__ and install it.
        2. Download the **64-bit ARM desktop image** (``ubuntu-24.04.x-desktop-arm64.iso``) from the `Ubuntu 24.04 ARM page <https://cdimage.ubuntu.com/releases/24.04/release/>`__. The normal ``amd64`` image does not work here.
        3. Open UTM, click **+**, then select **Virtualize** and **Linux**.
        4. Set the memory to **8192 MB** and the CPU cores to **4**, and select the downloaded Ubuntu file as the boot ISO image.
        5. Set the disk size to **40 GB**, save the virtual machine and start it.

        **Intel**

        1. Download `VirtualBox <https://www.virtualbox.org/wiki/Downloads>`__ for **macOS / Intel hosts** and install it.
        2. Follow steps 2 to 6 from the **Windows** tab.

    .. tab-item:: Linux
        :sync: linux

        1. Install VirtualBox (Ubuntu/Debian):

           .. code-block:: bash

               sudo apt update
               sudo apt install virtualbox

           If your distribution does not offer this package, download it from the `VirtualBox page <https://www.virtualbox.org/wiki/Linux_Downloads>`__.

        2. Download the **Desktop image** (``amd64``) from the `Ubuntu 24.04 page <https://releases.ubuntu.com/24.04/>`__.
        3. Open VirtualBox and click **New**. Enter a name and select the downloaded Ubuntu file as the **ISO image**.
        4. Turn **off** the unattended installation. Otherwise your Ubuntu user may not be allowed to use ``sudo``.
        5. Set the memory to **8192 MB**, the processors to **4** (or half of what your computer has) and the disk size to **40 GB**.
        6. Finish the wizard and click **Start**.

Step 2: Install Ubuntu
----------------------

1. In the virtual machine window, select **Try or Install Ubuntu** and follow the installer.
2. When asked how to install, choose **Erase disk and install Ubuntu**. Inside the virtual machine this erases only its own virtual disk, not your computer.
3. Restart when the installer asks for it. If the virtual machine hangs on a black screen or opens the installer again, shut it down, remove the Ubuntu ISO from its CD/DVD drive and start it again.

To let the window resize and to share the clipboard, open a terminal in Ubuntu and install the guest tools.

For VirtualBox:

.. code-block:: bash

    sudo apt update
    sudo apt install virtualbox-guest-utils virtualbox-guest-x11

For UTM:

.. code-block:: bash

    sudo apt update
    sudo apt install spice-vdagent

Then restart the virtual machine. In VirtualBox, also select **Devices > Shared Clipboard > Bidirectional**.

Step 3: Install ROS 2 Jazzy
---------------------------

Inside the virtual machine, follow the official `ROS 2 Jazzy Installation Guide <https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html>`__ and choose the **Desktop Install**, which includes RViz.

Then load ROS 2 automatically in every new terminal:

.. code-block:: bash

    echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
    source ~/.bashrc

Step 4: Connect to the Robot
----------------------------

Keep the default network setting of the virtual machine (**NAT** in VirtualBox, **Shared Network** in UTM). The virtual machine then uses the connection of your computer.

1. Connect **your computer**, not the virtual machine, to the same network as the robot: :doc:`../driving/connecting`.
2. In the virtual machine, check that you can reach the robot. Use its IP address, because the ``.local`` name may not work from a virtual machine:

   .. code-block:: bash

       ssh ubuntu@<ROBOT_IP>

3. Close the SSH session with ``exit`` and follow the :ref:`Zenoh Setup <zenoh_setup>`. The virtual machine needs it to see the robot's ROS 2 topics.

.. tip::

    If RViz crashes or its window stays black, start it without graphics acceleration:

    .. code-block:: bash

        LIBGL_ALWAYS_SOFTWARE=1 rviz2


.. _docker_setup:

Using Docker Instead
####################

Docker is a lighter alternative if you need only the ROS 2 **terminal tools**, such as listing topics or driving the robot with the keyboard.
For RViz and the simulation, use Ubuntu or a virtual machine.

1. Install Docker while you have internet access:

   .. tab-set::
       :sync-group: os

       .. tab-item:: Windows
           :sync: windows

           Install `Docker Desktop for Windows <https://docs.docker.com/desktop/setup/install/windows-install/>`__ and start it. Run the next commands in PowerShell.

       .. tab-item:: macOS
           :sync: macos

           Install `Docker Desktop for Mac <https://docs.docker.com/desktop/setup/install/mac-install/>`__ and start it. Choose the version for your chip (Apple Silicon or Intel). Run the next commands in Terminal.

       .. tab-item:: Linux
           :sync: linux

           Install `Docker Engine <https://docs.docker.com/engine/install/>`__. If you get a permission error, put ``sudo`` in front of the ``docker`` commands.

2. Create a container with ROS 2 Jazzy and open a terminal in it:

   .. code-block:: bash

       docker run -it --name ros2-jazzy ros:jazzy

3. Inside the container, install Zenoh and the keyboard teleoperation tool:

   .. code-block:: bash

       apt update
       apt install -y ros-jazzy-rmw-zenoh-cpp ros-jazzy-teleop-twist-keyboard

4. Connect your computer to the same network as the robot: :doc:`../driving/connecting`.
5. Inside the container, run the commands from :ref:`Configure Workstation Terminal <configure_terminal>`, then check that you can see the robot's topics:

   .. code-block:: bash

       ros2 topic list

To leave the container, type ``exit``. To open it again later, run the following command and repeat step 5:

.. code-block:: bash

    docker start -ai ros2-jazzy


Testing the connection
######################

.. note:: 

    This section assumes that you already have Ubuntu 24.04 and ROS 2 Jazzy installed on your workstation.


Testing Ubuntu Installation
---------------------------

To check your Ubuntu version, run:

.. code-block:: bash

    lsb_release -a


You should see output confirming you are running **Ubuntu 24.04 LTS**.

Something like this: 

.. code-block:: bash

    No LSB modules are available.
    Distributor ID:	Ubuntu
    Description:	Ubuntu 24.04.2 LTS
    Release:	24.04
    Codename:	noble


Testing ROS 2 Installation
--------------------------

To verify ROS 2 is installed correctly and check its version, run:

.. code-block:: bash

    which ros2

You should see something like:

.. code-block:: bash

    /opt/ros/jazzy/bin/ros2

Testing Connection to the Robot
-------------------------------

.. note:: 

    This section assumes you have already received your robot. 
    If you are still waiting, you can skip this section until your robot arrives.

Once Ubuntu and ROS 2 are confirmed working, you can test the connection to your robot.
First, follow the connection guide: :doc:`../driving/connecting`.

If you use a virtual machine or Docker, complete the :ref:`Zenoh Setup <zenoh_setup>` first.

After connecting, list the active ROS 2 topics:

.. code-block:: bash
    
    ros2 topic list

You should see something like this:

.. code-block:: bash

    /action_info
    /battery_state
    /buzz
    /camera/image_raw/compressed
    /client_count
    /cmd_vel
    /connected_clients
    /continue_clicked
    /curr_route
    /curve

.. note:: 

    The actual list of topics may be much longer than the examples shown here. 
    The goal is simply to confirm that your workstation is correctly connected to the robot and able to see ROS 2 topics.

If you see a list of topics, your workstation is successfully connected and ready to use.



.. _zenoh_setup:

Zenoh Setup
###########

Zenoh is a communication middleware that enables efficient data exchange between distributed systems, such as your workstation and robot. It is particularly useful for robotics because it handles unstable network connections (like Wi-Fi) much better than the default ROS 2 middleware.

Installation Prerequisites 
--------------------------

Ensure the Zenoh RMW is installed on your workstation.

.. code-block:: bash

    sudo apt update
    sudo apt install ros-jazzy-rmw-zenoh-cpp -y

.. note:: 

    Ensure your workstation and the robot are running the same version of ``ros-jazzy-rmw-zenoh-cpp``.


Establishing the Connection
---------------------------

To connect your workstation to the robot, you will manually configure the ROS 2 environment in your terminal to act as a Zenoh Client.

Step 1: Prepare the Robot
~~~~~~~~~~~~~~~~~~~~~~~~~

SSH into your robot following the :doc:`../driving/connecting` guide and ensure the Zenoh Router is running. This acts as the bridge for your connection. 

**Verify the Router is Running**: Open a new terminal window on the robot (SSH in again) and run:

.. code-block:: bash 

    pgrep -a zenoh

You should see output similar to ``[PID] rmw_zenohd``. If you see nothing, the router is not running.


.. _configure_terminal:

Step 2: Configure Workstation Terminal
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Open a new terminal on your computer. Run the following commands to configure this specific terminal session to connect to the robot.

.. important::

    The ``ROS_DOMAIN_ID`` on your workstation **must match** the one set on the robot (the default is ``0``). If they do not match, the workstation will not see any topics even if the Zenoh connection is established.

.. code-block:: bash

    # 1. Select Zenoh as the middleware
    export RMW_IMPLEMENTATION=rmw_zenoh_cpp

    # 2. Set the Domain ID (Must match the robot)
    export ROS_DOMAIN_ID=0

    # 3. Disable local multicast (forces direct connection)
    export ZENOH_SCOUT_MULTICAST_ENABLED=false

    # 4. Configure the connection to the robot (Replace <ROBOT_IP>)
    export ZENOH_CONFIG_OVERRIDE='mode="client";connect/endpoints=["tcp/<ROBOT_IP>:7447"]'


Step 3: Verify Connection
~~~~~~~~~~~~~~~~~~~~~~~~~

Once connected, you can run standard ROS2 tools from your workstation.


Keyboard Teleoperation
**********************

To drive the robot using your keyboard:

.. code-block:: bash

    ros2 run teleop_twist_keyboard teleop_twist_keyboard


Visualization and Plotting
**************************

To view sensor data:

.. code-block:: bash

    rviz2


Disconecting
------------

To return your terminal to its default local state,
simply close the terminal window or unset the configuration variables:

.. code-block:: bash 

    unset RMW_IMPLEMENTATION
    unset ZENOH_SCOUT_MULTICAST_ENABLED
    unset ZENOH_CONFIG_OVERRIDE


Next Steps
##########

Now that your workstation is set up, you can continue in one of two ways:

- If you are still waiting for your robot, try out the :doc:`./simulation` to get familiar with the system.
- If you already have a robot, follow the guide :doc:`../driving/connecting` to connect to the robot and start driving it.

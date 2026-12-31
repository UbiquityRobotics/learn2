Connecting to the Robot
=======================

.. important::

    This page assumes that you are using one of our **newest generation robots**, the **Magni Gen 6**.
    
    For information about **older robot generations or images**, please refer to our `Legacy Documentation <https://learn.ubiquityrobotics.com/noetic_quick_start_connecting>`_.

Magni 6 robots broadcast their own Wi-Fi network by default.
You can connect via this Wi-Fi or integrate the robot into your local network.

.. note:: 

    When first unboxed or after flashing a fresh image, the robot will always start by broadcasting its own Wi-Fi network.

.. warning:: 

    While connected to the robot's Wi-Fi, you will **not** have internet access. 
    To use both the robot and the internet, switch to the local network option.

To also run ROS 2 tools (such as RViz) on your own computer, set up a workstation: :doc:`../requirements/workstation`.

----

.. _prepare_computer:

Prepare Your Computer (Windows, macOS or Linux)
###############################################

You can connect to the robot from **Windows**, **macOS** or **Linux**. Do this once, **while you still have internet access**.

Select your operating system. The rest of the page will then show the steps for it:

.. tab-set::
    :sync-group: os

    .. tab-item:: Windows
        :sync: windows

        **1. Open a terminal**

        Open the **Start** menu, type ``PowerShell`` and press Enter.

        **2. Check that SSH is installed**

        .. code-block:: powershell

            ssh -V

        If you see a version number, SSH is installed. If PowerShell says that ``ssh`` is not recognized, open PowerShell with **Run as administrator** and install it:

        .. code-block:: powershell

            Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0

        **3. Install nmap** (optional, helps you find the robot on your local network)

        Download the Windows installer from `nmap.org <https://nmap.org/download.html#windows>`__ and run it. Keep the default options, including **Npcap**.

        Close PowerShell and open it again, so that it finds the newly installed commands.

    .. tab-item:: macOS
        :sync: macos

        **1. Open a terminal**

        Press **Cmd + Space**, type ``Terminal`` and press Enter.

        **2. SSH**

        SSH is already installed on macOS.

        **3. Install nmap** (optional, helps you find the robot on your local network)

        With `Homebrew <https://brew.sh>`__:

        .. code-block:: bash

            brew install nmap

        If you don't use Homebrew, download the macOS installer from `nmap.org <https://nmap.org/download.html#macosx>`__.

    .. tab-item:: Linux
        :sync: linux

        **1. Open a terminal**

        Press **Ctrl + Alt + T**, or open **Terminal** from your applications menu.

        **2. Install SSH and nmap** (Ubuntu/Debian)

        ``nmap`` is optional and helps you find the robot on your local network.

        .. code-block:: bash

            sudo apt update
            sudo apt install openssh-client nmap

----

.. _connect_AP:

Option 1: Connect via Robot's Wi-Fi
###################################

.. note:: 

    This section assumes you already unboxed and set up the robot.

    
1. Power on the robot.

2. Connect your computer to the Wi-Fi network:

    - **SSID:** ``UbiquityRobotXXXX``
    - **Password:** ``robotseverywhere``

.. image:: /_static/connecting/robot_name.jpg
    :alt: Robot's AP name
    :width: 400px
    :align: center

|

.. image:: /_static/connecting/robot_password.jpg
    :alt: Robot's password for Wi-Fi
    :width: 400px
    :align: center

|


3. Open a terminal on your computer (see :ref:`Prepare Your Computer <prepare_computer>`) and SSH into the robot. The command is the same on Windows, macOS and Linux:

    .. code-block:: bash

        ssh ubuntu@192.168.0.1

    .. important:: 

        The IP ``192.168.0.1`` is static and is valid for all of the robots.

        Meaning that for every robot, when the robot emits its own Wi-Fi you can SSH through this IP.

4. If you are asked whether you want to continue connecting, type ``yes`` and press Enter. Enter the SSH password when prompted: **ubuntu**. Note that the password will not be visible while typing.

.. image:: /_static/connecting/SSH_url.png
    :alt: SSH-ing to the robot through Robot's Wi-Fi
    :width: 400px
    :align: center

|

You are now connected directly to the robot.

.. TODO: Here you can add the outcome of the ssh of the robot, do the ls command or something inside the robot.

.. image:: /_static/connecting/SSH_outcome.png
    :alt: The outcome of the SSH to the robot
    :width: 800px
    :align: center

| 


..  TODO: Video of connecting to the robot through AP mode.

.. **Coming soon:** step-by-step video tutorial.

If you successfully connected to the robot you can now drive it through the terminal.
Follow this guide: :doc:`./teleop` to see how to do it.


Option 2: Connect via Local Network 
###################################

.. note::
    
    This method allows simultaneous access to the robot **and** the internet.

.. important:: 

    Finishing this step will cause the terminal to become unresponsive. 
    This is expected behavior, as the connection is switching from the robot's Wi-Fi network to the local network.
    
    You may safely close the terminal once it stops responding.



1. First connect to the robot via robots Wi-Fi (see :ref:`Option 1 <connect_AP>`).

2. From the SSH session, connect the robot to your Wi-Fi network. This command runs on the robot, so it is the same on every operating system:

.. code-block:: bash

    sudo nmcli device wifi connect <Local_Network_name> password <password>


Example:

.. code-block:: bash

    sudo nmcli device wifi connect mywifi password mypass1234


.. image:: /_static/connecting/connect_robot_to_internet.jpg
    :alt: Connecting robot to internet
    :width: 800px
    :align: center

| 

.. tip::

    If the robot cannot find your local network, first list nearby Wi-Fi networks from the robot:

    .. code-block:: bash

        nmcli device wifi list

    If your local Wi-Fi (SSID) does not appear in the list, restart the robot and try the connection process again.

.. .. important:: 

..     This step will cause the terminal to become unresponsive. 
..     This is expected behavior, as the connection is switching from the robot's Wi-Fi network to the local network.
    
..     You may safely close the terminal once it stops responding.

.. .. note:: 

..     This step will cause the terminal to become unresponsive. 
..     This is expected behavior, as the connection is switching from the robot's Wi-Fi network to the local network.
    
..     You may safely close the terminal once it stops responding.



3. Connect your computer to the same local network as the robot, then find the robot's new IP address (hostname: ``ubiquityrobotXXXX``).

.. tip::

    Try the robot's hostname first. Replace ``XXXX`` with the four characters from the name of your robot's Wi-Fi:

    .. code-block:: bash

        ssh ubuntu@ubiquityrobotXXXX.local

    If this connects, you can skip the rest of this step and step 4. It does not work on every network. If it fails, find the IP address as described below.

You can find the robot's IP address in two ways:

- **Simple way (if you have access to router credentials)**: Log in to your router settings and locate the robot in the list of connected devices.
- **Alternative**: Scan your local network using ``nmap``.

a. **Method 1 - Router Settings**

If you know your router credentials, first determine your default gateway by running the following command in a local terminal (not in the SSH session):

.. tab-set::
    :sync-group: os

    .. tab-item:: Windows
        :sync: windows

        .. code-block:: powershell

            ipconfig

        Find the adapter you are connected with (for example ``Wireless LAN adapter Wi-Fi``) and look for the ``Default Gateway`` line:

        .. code-block:: text

            Default Gateway . . . . . . . . . : 192.168.1.1

    .. tab-item:: macOS
        :sync: macos

        .. code-block:: bash

            route -n get default

        Look for the ``gateway`` line:

        .. code-block:: text

            gateway: 192.168.1.1

    .. tab-item:: Linux
        :sync: linux

        .. code-block:: bash

            ip route

        Look for the line that starts with ``default via``:

        .. code-block:: text

            default via 192.168.1.1

The IP address shown is your default gateway.
Enter this IP into your web browser to open the router login page.

After logging in, navigate to the connected devices section and look for the robot. 
It should appear as ``ubiquityrobotXXXX``, where ``XXXX`` represents four hexadecimal characters.

For reference, our connected devices sections looks like this (your interface may differ):

.. image:: /_static/connecting/robot_name_in_router_list.jpg
    :alt: The robot name screenshotted from the router list.
    :width: 800px
    :align: center

| 

b. **Method 2 - Using** ``nmap``

If you haven't installed ``nmap`` yet, see :ref:`Prepare Your Computer <prepare_computer>`.

Find your computer's IP address and network mask, then scan the network. Run these commands in a local terminal (not in the SSH session):

.. tab-set::
    :sync-group: os

    .. tab-item:: Windows
        :sync: windows

        Find your IP address and mask:

        .. code-block:: powershell

            ipconfig

        Under the adapter you are connected with (for example ``Wireless LAN adapter Wi-Fi``), look for these two lines:

        .. code-block:: text

            IPv4 Address. . . . . . . . . . . : 192.168.1.100
            Subnet Mask . . . . . . . . . . . : 255.255.255.0

        Convert the subnet mask to its short form using the :ref:`table below <subnet_masks>`. Here, ``255.255.255.0`` is ``24``.

        Scan the network:

        .. code-block:: powershell

            nmap -sn <IP>/<MASK>

    .. tab-item:: macOS
        :sync: macos

        Find the name of your network interface:

        .. code-block:: bash

            route -n get default

        Look for the ``interface`` line, for example ``interface: en0``. Use that name in the next two commands, which print your IP address and your subnet mask:

        .. code-block:: bash

            ipconfig getifaddr en0
            ipconfig getoption en0 subnet_mask

        Convert the subnet mask to its short form using the :ref:`table below <subnet_masks>`. For example, ``255.255.255.0`` is ``24``.

        Scan the network:

        .. code-block:: bash

            nmap -sn <IP>/<MASK>

    .. tab-item:: Linux
        :sync: linux

        Determine your device's IP address and network interface:

        .. code-block:: bash

            ip route get 1.1.1.1

        The output includes your IP address (after ``src``) and the interface name (after ``dev``, for example ``wlp2s0`` or ``enp3s0``).

        Now find the network mask:

        .. code-block:: bash

            ip -brief addr

        Locate the same interface in the list. Its IP address ends with the mask, for example ``192.168.1.100/24``. Copy the full address together with the mask.

        Scan the network:

        .. code-block:: bash

            nmap -sn <IP>/<MASK>

For example, with the IP address ``192.168.1.100`` and the mask ``24``:

.. code-block:: bash

    nmap -sn 192.168.1.100/24

.. _subnet_masks:

Common subnet masks and their short form:

=================== ==========
Subnet mask         Short form
=================== ==========
``255.255.255.0``   ``24``
``255.255.254.0``   ``23``
``255.255.252.0``   ``22``
``255.255.0.0``     ``16``
=================== ==========

This scans your network and returns a list of connected devices along with their IP addresses. 
Look for the hostname ``ubiquityrobotXXXX``.

If no hostnames are shown, run the scan again with administrator rights: put ``sudo`` in front of the command on macOS and Linux, or open PowerShell with **Run as administrator** on Windows. The list then also shows the manufacturer of each device. The robot appears as a **Raspberry Pi**.

Once identified, you can use this IP address to SSH into the robot.

.. important:: 

    The ``nmap`` command will only detect the robot if it is on the same local network.
    Ensure your computer is connected to the same network that the robot was connected to in the previous step.

4. SSH into the robot using the IP. The command is the same on every operating system:

.. code-block:: bash

    ssh ubuntu@[ROBOT_IP]

.. image:: /_static/connecting/robot_local_net_ssh.jpg
    :alt: SSH-ing into the robot trough the Local Network
    :width: 800px
    :align: center

| 

You are now connected through the local network with the internet access.

.. **Coming soon:** step-by-step video tutorial.

Test your connection by driving the robot: :doc:`./teleop`.

----

Next Steps
##########

Now that your robot is connected with internet access, you can start interacting with it.
A good first step is driving the robot manually. 

We provide two simple options:

- :doc:`Driving the robot through the terminal <./teleop>` which you may have already tested if you followed the guide.
- :doc:`Driving the robot through our custom mapping application <./ez_map_simple_drive>`

Try them out to verify your setup and begin exploring the robot's capabilities.

Driving the robot through EZ-Map
================================

EZ-Map is our web application for driving, mapping and automating the robot.
This page shows only how to drive the robot with it.

To drive the robot using EZ-Map, follow these steps:

1. Make sure you are connected to the robot, see :doc:`./connecting` for details.
   Write down the robot's IP, as you will need it to open EZ-Map.

2. Make sure the robot's wheels are locked, meaning you can't push the robot around by hand.

3. Open EZ-Map in your browser at:

.. code-block:: bash

    http://<ROBOT-IP>/

.. warning::

    Place the robot on the ground before driving to prevent it from falling off a table.

    Our robots are meant to be table-top robots and we take measures against this, however the risk is always there.

4. Drive the robot. Depending on your device you will see:

- A keyboard panel, on a computer.

    .. image:: /_static/ez_map/v2/overview_desktop.png
        :alt: EZ-Map on a computer screen
        :align: center

  Drive with ``W`` (forward), ``X`` (backward), ``A`` and ``D`` (turn), or with the arrow keys. ``S`` or the space bar stops the robot.
  You can also click the buttons on the panel. The **Linear** and **Angular** sliders set the driving and turning speed.

- A joystick, on a phone or tablet.

    .. image:: /_static/ez_map/v2/overview_phone.png
        :alt: EZ-Map on a phone in portrait mode
        :width: 300px
        :align: center

  Drag the joystick in the direction you want to drive. The slider under it sets the speed.

----

Congratulations!

You have successfully driven the robot using EZ-Map.
To learn more about the features of EZ-Map, see: :doc:`../ez_map/ez_map_intro`.

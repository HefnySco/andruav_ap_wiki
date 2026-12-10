.. _de-rpi-image-tools-bash:

DE App Management
=================

The **DE App Management** page controls the DroneEngage services of your
unit. Use it to start and stop the modules, to run the on-board simulator and
to clean the caches and the logs.

.. image:: ./images/de_2026_12/cockpit_de_app_management.png
   :alt: DE App Management page with the service rows, the action selectors and the color legend
   :align: center

|

Open the Page
-------------

#. Open the admin interface and log in with the ``pi`` user:

   * On your network: ``https://droneengage.local:9090``
   * On the unit Access Point: ``https://192.168.9.1:9090``

#. In the left menu, click **DE App Management**.

You can also open the page directly:

``https://droneengage.local:9090/de_plugin_bash/de_plugin_bash``

.. note::

   The camera rows (**RPI-CAM**) are not on this page any more. Use the
   :ref:`DE Cameras <de-rpi-image-tools-cameras>` page for all camera
   settings.

----

How to Run a Command
--------------------

Each row has a **Name**, a **Description** and an **Action** column.

#. If the row has an **Action** selector, select the action.
#. Click **Run**.
#. Read the result in the **Output** area. The row shows **● running**, then
   **✓ done** or **✗ failed**.

----

Color Legend
------------

A colored dot before each name, and the color of the **Run** button, show
the effect of the command:

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Legend
     - Meaning
   * - **Enable**
     - Turns something on. Safe.
   * - **Temporary**
     - A state change that goes back at the next reboot.
   * - **Test / Sim**
     - Simulator actions. No effect on a real drone.
   * - **Destructive**
     - Deletes files, or makes a change that stays after a reboot.

----

Commands
--------

The service rows (**DE Services**, **Sound**, **GPIO**, **Telnet**) have the
same four actions:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Action
     - Result
   * - **Enable AutoStart**
     - Starts the service now and starts it at each boot.
   * - **Stop**
     - Stops the service now. It starts again at the next boot.
   * - **Restart**
     - Restarts the service now. The autostart setting does not change.
   * - **Disable AutoStart**
     - Stops the service and does not start it at boot.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Row
     - Description
   * - **DE Services**
     - The core services: ``de_communicator``, ``de_mavlink`` and
       ``de_camera``.
   * - **Sound**
     - The sound module (``de_snd``). See :ref:`de-plugin-sound`.
   * - **GPIO**
     - The GPIO module (``de_rpi_gpio``). See :ref:`de-plugin-gpio`.
   * - **Telnet**
     - A remote terminal on the DroneEngage bus (``de_telnet``). **Destructive.**
       Do not enable it if you do not know its risk. Set ``allowed_users`` in
       its configuration file.
   * - **Drone Simulation**
     - Runs SITL simulators on the unit. Action: **1 (single drone)**,
       **2 (two drones)** or **Stop**.
   * - **Clear DE Caches**
     - Deletes the ``.local`` files, so that the modules read the new
       configuration. **Destructive.**
   * - **Clear Logs**
     - Deletes all the logs. **Destructive.**

----

Output Area
-----------

The **Output** area shows the output of each command while it runs. The
badge at the top shows **Running…** or **Idle**. Click **Clear** to remove
the messages.

----

Typical Workflows
-----------------

**Start the system and keep it on at boot:**

#. In **DE Services**, select **Enable AutoStart**.
#. Click **Run**.
#. Make sure that the Output area shows **✓ done**.

**Apply configuration changes:**

#. Change the configuration (for example in :ref:`Account Setup
   <de-rpi-image-tools-account>` or with the File Navigator).
#. In **Clear DE Caches**, click **Run**.
#. In **DE Services**, select **Restart**, then click **Run**.

**Test without a drone:**

#. In **Drone Simulation**, select **1 (single drone)**, then click **Run**.
#. Connect with the WebClient and test.
#. In **Drone Simulation**, select **Stop**, then click **Run**.

.. warning::

   **Enable AutoStart** and **Disable AutoStart** stay after a reboot. Use
   **Stop** and **Restart** for a temporary change.

----

Video Tutorials
---------------

`DroneEngage Video Tutorials <https://www.youtube.com/playlist?list=PLaQ5l-vCXKg_GgTBfKlwrkSAKYYwATW9E>`_

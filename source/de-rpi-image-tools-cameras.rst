.. _de-rpi-image-tools-cameras:

DE Cameras
==========

The **DE Cameras** page shows the cameras of the unit and the camera modules.
Use it to:

* select which cameras go to the video stream,
* select which camera feeds the tracker and the AI,
* select the camera of the precision landing,
* turn the camera modules on and off.

The page uses :ref:`de_capture <de-module-capture>`. You do not edit
configuration files.

.. image:: ./images/de_2026_12/cockpit_de_cameras.png
   :alt: DE Cameras page with the cameras, the camera modules and the Tracker + AI source
   :align: center

|

Open the Page
-------------

#. Connect your computer to the same network as the unit, or to the unit
   Access Point.
#. Open the admin interface and log in with the ``pi`` user:

   * On your network: ``https://droneengage.local:9090``
   * On the unit Access Point: ``https://192.168.9.1:9090``

#. In the left menu, click **DE Cameras**.

You can also open the page directly:

``https://droneengage.local:9090/de_plugin_cameras/de_plugin_cameras``

.. note::

   If your unit has a different host name, use that name in place of
   ``droneengage``. If ``droneengage.local`` does not work on your computer,
   use the IP address of the unit.

The page reads the live state again every 5 seconds. The label at the top
right shows **Live state · updates every 5 s**. When ``de_capture`` does not
run, the label shows **Configured setup (de_capture is not reporting live
state)**. The page then shows the saved setup, not the live state.

----

The Cameras Area
----------------

Each card shows one camera that ``de_capture`` found.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Item
     - Meaning
   * - Type chip
     - ``CSI`` (a Raspberry Pi ribbon camera), ``USB`` (a USB camera),
       ``FILE`` (a test video file) or ``CAM`` (type not known yet).
   * - Name
     - The camera name, for example ``C270``.
   * - Status line
     - The frame rate and the state: **Streaming**, **Starting**,
       **Idle** or **Error**. After an error the line shows how many times
       the camera restarted.
   * - Dot
     - Green: the camera streams. Red: the camera has an error.
   * - Module chips
     - The modules that use this camera, for example **Tracker** and
       **Perception AI**.

If no card shows, the page shows **No cameras found.** Make sure that the
camera is connected, then restart ``de_capture``.

----

The Camera Modules Area
-----------------------

Each installed camera module has a row with a status dot and an **On / Off**
switch.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Row
     - Settings
   * - **Camera** (``de_camera.service``)
     - **Video cameras**: select the cameras that you want to see in the
       WebClient. Each selected camera is one video track.
   * - **Tracker** (``de_tracker.service``)
     - The visual tracker. See :ref:`de-module-tracker`.
   * - **Perception AI** (``de_perceive.service``)
     - The AI detection. See :ref:`de-module-perceive`.
   * - **Precision Landing** (``de_precland.service``)
     - **Camera**: select the downward camera, or **None**. See
       :ref:`de-module-precland`.
   * - **IR Camera** (``de_ir_camera.service``)
     - The thermal camera. See :ref:`de-module-thermal`.

A row shows only when its module is installed. If no module is installed,
the page shows **No camera modules are installed.**

**Tracker + AI source** selects one camera for the tracker and the AI
together:

* **Auto (follows the video selected in the WebClient)** — the tracker and
  the AI use the video that the operator selects in the WebClient. Use this
  value in most cases.
* **A camera name** — the tracker and the AI always use this camera.

----

How to Select the Video Cameras
-------------------------------

#. In the **Camera** row, set the switch to **On**.
#. In **Video cameras**, select each camera that you want to stream.
#. Click **Apply**.
#. In the WebClient, each selected camera shows as a video track.

----

How to Use a Camera for Tracking and AI
---------------------------------------

#. In the **Tracker** row, set the switch to **On**.
#. In the **Perception AI** row, set the switch to **On** (optional).
#. In **Tracker + AI source**, select **Auto** or one camera.
#. Click **Apply**.

.. warning::

   If you select a fixed camera that is not in **Video cameras**, the page
   shows: *The fixed Tracker + AI camera is not in the video set. Tracking
   drawings will appear on no video stream.* Add the camera to
   **Video cameras**, or select **Auto**.

If the page shows *Perception AI does not read the shared Tracker + AI
channel*, the ``de_perceive`` configuration reads a different channel. Fix
the ``de_perceive`` configuration before you change the source.

----

How to Select the Precision Landing Camera
------------------------------------------

#. In the **Precision Landing** row, set the switch to **On**.
#. In **Camera**, select the downward camera.
#. Click **Apply**.

----

Apply or Discard the Changes
----------------------------

When you change a value, the **Apply** and **Discard** buttons show.

* Click **Apply** to save and use the changes. The video stops for about
  2 seconds while the modules restart.
* Click **Discard** to go back to the live setup.

The **Output** box shows the result, for example *video cameras saved*,
*routes saved*, *enabled: …* or *restarted: …*. If nothing changed, it shows
*Nothing changed.*

----

Legacy Camera Mode
------------------

When a legacy camera service (the old ``v4l2loopback`` path) owns the
cameras, the page shows **Legacy camera mode is running.** The page is then
read-only. Stop the legacy mode from the shell first. See
:ref:`de-module-capture`.

.. note::

   The camera controls were removed from :ref:`DE App Management
   <de-rpi-image-tools-bash>`. Use this page for all camera settings.

.. _de-module-capture:

==============================
Capture Module (de_capture)
==============================

``de_capture`` owns the cameras of a DroneEngage unit. It opens each camera
one time and shares the raw frames with all the modules that need video:
the video stream, the tracker, the AI and the precision landing.

``de_capture`` is the **default camera path** on new Raspberry Pi images.
It replaces the old ``rpicam-vid | ffmpeg | v4l2loopback`` chain.

.. image:: ./images/de_2026_12/de_capture_pipeline.svg
   :align: center
   :alt: Camera to de_capture worker to frame bus rings to the consumer modules

|

Why a Capture Module
====================

In the old path, one ``rpicam-vid`` process ran for each camera. ``ffmpeg``
encoded the frames again, and ``v4l2loopback`` wrote them into a virtual
kernel device. Each module then read its own copy.

With ``de_capture``:

#. One process opens each camera one time.
#. It writes raw I420 frames into a shared-memory ring (the **frame bus**).
#. Each module maps the ring in read-only mode and reads the frames in place.

The result: no kernel module, no ``ffmpeg`` and no extra copy for each
module. CPU load and latency go down.

|

Channels and Routes
===================

A module does not connect to a camera. It connects to a named **channel**
socket under ``/tmp/de_capture`` (for example ``stream.sock``,
``trk.sock`` or ``land.sock``).

A **route** connects a channel to a camera. When you change a route, the
modules connect again by themselves. You do not change the module
configuration.

.. image:: ./images/de_2026_12/de_capture_routes.svg
   :align: center
   :alt: Channels stream, trk and land routed to the cameras

|

.. list-table::
   :header-rows: 1
   :widths: 20 30 50

   * - Channel
     - Typical consumer
     - Use
   * - ``stream``
     - ``de_camera``
     - Video stream to the WebClient (WebRTC) and recording.
   * - ``trk``
     - ``de_tracker``, ``de_perceive``
     - Object tracking and AI detection.
   * - ``land``
     - ``de_precland``
     - Downward camera for precision landing.

On a Raspberry Pi image, use the :ref:`DE Cameras <de-rpi-image-tools-cameras>`
page in the admin interface to select the cameras and the routes. You do not
have to edit a file.

|

Supported Cameras (Backends)
============================

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Backend
     - Cameras
   * - ``auto``
     - The default. It finds the Pi CSI cameras with libcamera and the USB
       cameras with V4L2. It ignores the Pi internal video nodes and the
       loopback devices.
   * - ``libcamera``
     - Raspberry Pi CSI cameras (IMX219, IMX708, IMX500 ...). It also gives a
       low-resolution stream from the ISP at no extra CPU cost.
   * - ``v4l2``
     - USB (UVC) cameras.
   * - ``rpicam_vid``
     - The IMX500 AI camera. ``rpicam-vid`` runs the on-sensor AI and gives
       the frames to ``de_capture``. The detections go to ``de_perceive``.
   * - ``replay``
     - A raw video file in a loop. Use it for tests without hardware.

|

Camera Policy
=============

Each camera has a ``policy``:

* ``warm`` — the camera opens at boot.
* ``on_demand`` — the camera opens when the first module connects and closes
  when the last module disconnects.

|

Configuration
=============

The module reads ``de_capture.config.module.json``. A short example:

.. code-block:: json

   "capture": {
       "socket_dir": "/tmp/de_capture",
       "channels": { "stream": {}, "trk": {}, "land": {} },
       "cameras":  { "cam0": { "backend": "libcamera", "policy": "warm",
                               "width": 1280, "height": 720, "fps": 15 } }
   }

* The ``camera`` block selects the cameras. Use ``camera_list`` for fixed
  cameras, or a scan range (``camera_start_index`` to ``camera_end_index``).
* The tools save the camera choices in ``de_capture.config.cameras.json``
  beside the module configuration. This file overrides the routes and the
  camera list at startup.
* The live state of each camera and channel is in
  ``/tmp/de_capture/state.json``.

.. tip::

   With more than one USB camera, use fixed ``device_num`` entries in
   ``camera_list``. In scan mode, ``/dev/video0`` can point to a different
   camera after a reboot or a USB re-plug.

|

Watch a Channel with Other Tools
================================

``framebus_to_v4l2`` copies a channel into a ``v4l2loopback`` device. Use
it to watch the feed with ``ffplay``, ``ffmpeg`` or OpenCV while the other
modules still read the same camera:

.. code-block:: bash

   sudo modprobe v4l2loopback video_nr=10 card_label="DE-BRIDGE" exclusive_caps=1
   framebus_to_v4l2 --socket /tmp/de_capture/stream.sock --device /dev/video10
   ffplay /dev/video10

``de_consume --socket /tmp/de_capture/stream.sock`` prints the frame rate and
the frame size of a channel.

|

Legacy Camera Path
==================

The ``v4l2loopback`` path is still available for debug and fallback (for
example the synthetic test stream). Force it with the ``legacy:`` prefix:

.. code-block:: bash

   enable_and_restart_rpi_cam.sh legacy:de_camera_rpi_cam.service

Do not run a legacy camera mode and ``de_capture`` at the same time. The
scripts stop the other mode first, because two processes cannot own one
camera.

|

For Developers
==============

* **Repository**: ``droneengage_capture``
* **Language**: C++17
* **Binary**: ``bin/de_capture`` (manager and worker roles in one binary)
* **Build**: ``./build.sh`` or ``./build.sh RELEASE``. ``libcamera-dev`` is
  optional.
* **Deep dive**: the ``wiki/`` folder of the repository (frame bus layout,
  process life cycle, backends, configuration keys).

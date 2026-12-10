.. _de-module-precland:

======================================
Precision Landing Module (de_precland)
======================================

``de_precland`` lands the vehicle on a marked pad. A downward camera looks
for an AprilTag landing board. The module calculates where the pad is
relative to the vehicle body and sends this position to ``de_mavlink``.
``de_mavlink`` gives it to ArduPilot as a MAVLink ``LANDING_TARGET``.

.. image:: ./images/de_2026_12/de_precland_overview.svg
   :align: center
   :alt: Downward camera to de_precland to de_mavlink LANDING_TARGET and de_camera stream

|

How It Works
============

#. The module reads frames from the downward camera. On new images it reads
   the ``land`` channel of :ref:`de_capture <de-module-capture>`.
#. It finds the AprilTag ``tag36h11`` markers of the landing board. The board
   has tags of different sizes, so the module sees tags at high and at low
   altitude.
#. It calculates **one** pose from the corners of all visible tags. A pose is
   available also when only a part of the board is in view.
#. It checks the pose (the safety gate of the module) and smooths it.
#. It sends ``PRECLAND_TARGET`` to ``de_mavlink`` and a status to the
   WebClient about two times each second.

The module never opens the flight controller link. ``de_mavlink`` owns the
link and applies a second safety gate.

|

Module States
=============

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - State
     - Meaning
   * - ``DISABLED``
     - The module does not look for the pad. The video still goes to the
       stream. This is the default at boot.
   * - ``SEARCHING``
     - The module looks for the pad. No valid target yet.
   * - ``LOCKED``
     - A valid target passes the gate. The module sends the target.
   * - ``DEGRADED``
     - The pad is in view, but the gate refuses the pose (high error or old
       data).
   * - ``ERROR``
     - A fatal fault: no camera, bad calibration or bad board layout.

The gate of the module needs:

* at least ``detection.min_tags`` visible tags (default 1),
* a reprojection error of not more than ``stability.max_reproj_rmse_px``
  (default 8 px),
* a fresh target: not older than ``stability.stale_timeout_ms``
  (default 1000 ms).

|

The Safety Gate in de_mavlink
=============================

``de_mavlink`` sends ``LANDING_TARGET`` to the flight controller only when
all of these are true:

* ``precland.enabled`` is ``true`` in ``de_mavlink.config.module.json``
  (default ``false``),
* the vehicle is armed,
* the flight mode is ``LAND`` or ``RTL``, or the current mission item in
  ``AUTO`` is a ``NAV_LAND``,
* the target is fresh (``max_target_age_ms``, default 300 ms),
* the tracker does not control the vehicle.

.. code-block:: json

   "precland": {
       "enabled": true,
       "allowed_modes": [12, 2],
       "allow_auto_land": true,
       "max_target_age_ms": 300,
       "max_send_hz": 10,
       "min_tags": 1,
       "frame": 12
   }

On the ArduPilot side, enable precision landing with a MAVLink source
(``PLND_ENABLED = 1``, ``PLND_TYPE = 1``).

.. warning::

   Test precision landing in SITL first. Then test it at low altitude with a
   pilot ready on the RC transmitter. See :ref:`de-simulators`.

|

Camera Calibration
==================

The pose is metric, so the module must know the lens of your camera. The
calibration data is in ``camera_registry.json``. Each unit, camera, mount
and resolution has its own entry. This file is never shared between units.

If the file is missing, the module still runs and streams the video. Its
status shows **CALIBRATION NEEDED**.

You can calibrate in two ways:

* **From the command line** with a printed chessboard:

  .. code-block:: bash

     ./bin/de_precland_calibrate --square-size-m 0.025 --cols 9 --rows 6 \
         --views 20 --device /dev/video0 --registry camera_registry.json --cam-id cam0

* **From the ground station** with the ``CALIBRATE`` action. Disable the
  detection first. The video keeps streaming, so you see the chessboard on
  the screen. The module refuses a result with an error of more than 1 px.
  Restart the module to use the new calibration.

|

Configuration
=============

The module reads ``de_precland.config.module.json``. The main sections:

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Section
     - Content
   * - ``camera``
     - ``source``: ``"framebus"`` (de_capture) or ``"v4l2"`` (a device).
       ``frame_bus_socket`` for example ``/tmp/de_capture/land.sock``.
       ``cam_id`` selects the calibration entry.
   * - ``target``
     - The board layout file (``landing-target.json``).
   * - ``detection``
     - ``enabled`` at boot, ``send_hz`` (default 10), ``min_tags``,
       ``de_camera_draw`` to draw the tag box on the video stream.
   * - ``stability``
     - The gate values and the smoothing (``ema_alpha``, default 0.4).
   * - ``calibration``
     - ``timeout_s`` (default 120) and ``max_rms_px`` (default 1.0).
   * - ``mount``
     - ``mount_rpy_deg``: the rotation of the camera mount.

|

Precision Landing on an Andruav Phone
=====================================

The same module runs inside the Andruav app. See
:ref:`andruav-de-native`.

|

For Developers
==============

* **Repository**: ``droneengage_precision_landing``
* **Language**: C++17 (OpenCV, aruco)
* **Binaries**: ``bin/de_precland``, ``bin/de_precland_calibrate``
* **Build**: ``./build.sh`` or ``./build_release.sh``
* **Self-test**: ``de_precland --selftest`` checks the configuration, the
  calibration and the board layout.
* The vision algorithm is a C++ version of the MIT-licensed
  `Wingxtra precision landing <https://github.com/Wingxtra-Aerospace/wingxtra-de-precision-landing>`_
  project.

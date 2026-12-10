.. _de-module-thermal:

=======================================
Thermal Camera Module (de_ir_camera)
=======================================

``de_ir_camera`` connects a thermal camera (MI48 sensor) to DroneEngage. It
finds hot spots (and, as an option, cold spots) in each thermal frame, and
it can mix the thermal image with a normal RGB camera image.

Typical uses are search and rescue (find a person at night), and inspection
of energy sites (find hot solar panels, cables or transformers).

.. youtube:: dI4fy4F1EEQ

|

.. image:: ./images/de_2026_12/webclient_thermal_stream.png
   :align: center
   :alt: WebClient showing the THERMAL video track of a unit

|

What It Does
============

* **Hot and cold spots** — the module finds the hot areas of the frame and
  sends them as observations (class ``hotspot`` or ``coldspot``, with the
  temperature in °C). The WebClient shows ``+`` markers on the video.
* **RGB + thermal fusion** — the module mixes the thermal image with an RGB
  camera. Display modes: IR only, video only, overlay, or picture in
  picture.
* **Video stream** — the thermal image and the fused image go to
  ``de_camera``, so you see them in the WebClient as normal video tracks.
* **Automatic reconnect** — when the sensor stops, the module opens it again.

The module detects and fuses. It does not track. To follow a hot object,
use the :ref:`tracker <de-module-tracker>` on the thermal or the fused video.

|

Thermal and Fused Video on the Frame Bus
========================================

With ``framebus.enabled`` the module shares two video channels:

* ``/tmp/de_ir_camera/thermal.sock`` — the thermal image (4 times larger
  than the sensor image by default),
* ``/tmp/de_ir_camera/fused.sock`` — the RGB + thermal image.

Any frame-bus module can read them. For example, set
``frame_bus_socket: "/tmp/de_ir_camera/fused.sock"`` in a ``de_camera``
camera entry to stream the fused image.

When :ref:`de_capture <de-module-capture>` owns the RGB camera, set
``camera.source`` to ``"framebus"`` and select a channel (for example
``stream``). Then the RGB camera feeds the video stream, the AI and the
thermal fusion at the same time.

|

Configuration
=============

The module reads ``de_ir_camera.config.module.json``. The main keys:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Key
     - Meaning
   * - ``camera.source_ir_port``
     - The serial port of the MI48 sensor. Use the stable
       ``/dev/serial/by-id/...`` path if possible.
   * - ``camera.source``
     - The RGB input: ``v4l2`` (a device) or ``framebus`` (de_capture).
   * - ``dual_camera.enabled``
     - Turns on the RGB + thermal fusion.
   * - ``dual_camera.display_mode``
     - 1 = IR only, 2 = video only, 3 = overlay, 4 = picture in picture.
   * - ``dual_camera.calibration``
     - The thermal-to-RGB alignment: scale, offset, rotation and alpha.
   * - ``framebus.enabled``
     - Shares the thermal and fused channels. Default ``false``.
   * - ``hotspot.*``
     - The spot detection: ``min_temp_c``, ``min_delta_c``,
       ``min_area_px``, ``max_spots``, ``coldspot_enabled``.
   * - ``tracking.camera_orientation``
     - The mount rotation: 0, 1, 2, 3 = 0°, 90°, 180°, 270°.

|

Align the Thermal and the RGB Image
===================================

The two cameras do not see the same area exactly. Align them one time for
each mount:

* From the ground station: the fusion calibration messages (6528 / 6529)
  change the scale, the offset, the rotation and the alpha of the thermal
  layer while you watch the fused video. **SAVE** writes the values to
  ``ir_fusion_calibration.json`` (the main configuration file does not
  change). **REVERT** goes back to the saved values, and **RESET** goes back
  to the defaults. The module loads the saved values at the next start.
* On a unit with a display: use the keyboard in the display window. Press
  ``r`` to reset the calibration and ``p`` to save it to the configuration
  file.

|

For Developers
==============

* **Repository**: ``IR/droneengage_IR_camera``
* **Language**: C++ (OpenCV)
* **Binary**: ``bin/de_ir_camera``
* **Dependency**: ``mi48_lib_c`` (MI48 sensor library)
* **Technical pages**: :doc:`technicals/vision/ir-camera/de-vision-ir-camera-technicals-overview`

.. _de-module-tracker:

==========================================
Visual Tracker Module (de_tracker)
==========================================

.. note::

   **Status: DEMO.** ``de_tracker`` is not supported for operations until
   DE-Pilot is complete. Use it for tests and evaluation.

``de_tracker`` follows one object in the camera video. You select the object
on the WebClient video, or the tracker locks on an object that
:ref:`de_perceive <de-module-perceive>` detects. The tracker sends the
position of the object on the message bus, and it can draw the tracking box
on the video stream.

|

The Three Controls on the WebClient
===================================

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Control
     - Function
   * - **Tracker** button
     - Arms or pauses the tracker. When you arm it, the tracker locks on the
       first object that the AI detects.
   * - **Eye** icon (AI Track)
     - Starts or pauses the AI detection in ``de_perceive``.
   * - **AI Driver** icon
     - The AI corrects the tracker. When the tracker box moves away from the
       object that the AI sees, the tracker starts again on the AI box.

You can also click or draw a rectangle on the video. This starts a manual
track on that area and removes the AI lock.

|

Camera Source
=============

The tracker reads the ``trk`` channel of
:ref:`de_capture <de-module-capture>`. On a Raspberry Pi, the
:ref:`DE Cameras <de-rpi-image-tools-cameras>` page sets the
**Tracker + AI source**:

* **Auto** — the tracker and the AI follow the video that you select in the
  WebClient.
* **A fixed camera** — the tracker and the AI always use this camera. Add
  this camera to the video set too, or you do not see the tracking box on a
  video stream.

The video quality dialog of the WebClient also sets the frame rate of the
tracker and the AI.

.. image:: ./images/de_2026_12/webclient_video_quality_dialog.png
   :align: center
   :alt: WebClient video quality dialog with stream quality, tracker and AI rate and native camera mode

|

Configuration
=============

The module reads ``de_tracker.config.module.json``. With ``de_capture``,
set ``camera.source`` to ``"framebus"``. The packaged configuration of the
Raspberry Pi image already does this. ``camera_orientation`` rotates the
frame (0, 1, 2, 3 = 0°, 90°, 180°, 270°).

|

For Developers
==============

* **Repository**: ``droneengage_visual_tracker``
* **Language**: C++ (OpenCV / ONNX)
* **Binary**: ``bin/de_tracker``
* **Deep dive**: the ``wiki/`` folder of the repository describes every
  combination of the tracker, AI Track and AI Driver controls, and the
  tracking messages.

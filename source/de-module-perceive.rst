.. _de-module-perceive:

===================================
AI Detection Module (de_perceive)
===================================

.. note::

   **Status: DEMO.** ``de_perceive`` is not supported for operations until
   DE-Pilot is complete. Use it for tests and evaluation.

``de_perceive`` finds objects in the camera video with a YOLO model: for
example persons, cars or boats. It sends one observation message for each
processed frame. The WebClient draws the boxes on the video, and the
:ref:`tracker <de-module-tracker>` can lock on a detected object.

.. image:: ./images/de_2026_12/webclient_ai_detection_boxes.png
   :align: center
   :alt: WebClient video with AI detection boxes on two persons and a dog

|

One Module, Many AI Accelerators
================================

One binary, ``de_perceive``, has all the backends. The ``"backend"`` key in
the configuration selects the backend.

.. list-table::
   :header-rows: 1
   :widths: 18 32 50

   * - Backend
     - Hardware
     - Model
   * - ``onnx``
     - Any CPU (Raspberry Pi, x86, Android)
     - YOLO11 / YOLO26 ``.onnx``
   * - ``hailo``
     - Raspberry Pi 5 with Hailo-8 / Hailo-8L
     - ``.hef``
   * - ``rknn``
     - Rockchip RK3588 NPU (Radxa Rock 5)
     - ``.rknn``
   * - ``imx500_udp``
     - Sony IMX500 AI camera
     - The AI runs on the camera sensor. No model file in the module.
   * - ``litert``
     - Android phone GPU (CPU fallback)
     - ``.tflite``

The module reads the video from the ``trk`` channel of
:ref:`de_capture <de-module-capture>`. With the IMX500, ``rpicam-vid`` runs
the AI on the sensor and sends the detections to ``de_perceive`` over UDP.

|

Use It from the WebClient
=========================

* Click the **eye** icon on the video bar to start or pause the detection.
* Select the object classes to detect from the class list.
* The detection boxes show on the video of the camera that the tracker and
  the AI use.

On a Raspberry Pi, select which camera feeds the tracker and the AI on the
:ref:`DE Cameras <de-rpi-image-tools-cameras>` page.

|

Model Packages
==============

A model package is a folder with the model file and a ``manifest.json``.
The same format works on Linux and on Android.

.. code-block:: text

   models/yolo11n/
   ├── manifest.json     required
   ├── yolo11n.onnx      the model file
   └── labels.txt        optional

.. code-block:: json

   {
     "name": "yolo11n",
     "version": "1.0.0",
     "format": "onnx",
     "model": "yolo11n.onnx",
     "input_w": 640,
     "input_h": 640,
     "classes": ["person", "bicycle", "car", "..."],
     "sha256": "<sha256 of the model file>"
   }

Set ``model_path`` to the folder. The module refuses the package if the
manifest is not valid, if the model file is missing, if the ``sha256`` is
not correct, or if the ``format`` does not agree with the backend.

To make a package for your own model:

#. Make a folder and copy the model file into it.
#. Get the hash with ``sha256sum <model-file>``.
#. Write ``manifest.json``.
#. Set ``model_path`` to the folder.

|

Configuration
=============

The module reads ``de_perceive.config.module.json``. The main keys:

* ``backend`` — ``onnx``, ``hailo``, ``rknn``, ``imx500_udp`` or ``litert``.
* ``model_path`` — a model package folder (or a model file with
  ``class_names``).
* ``auto_enable_detection`` — start the detection at boot.
* ``advanced_tracking`` — the rate and the track settings.

The configuration files accept C-style comments.

|

AI on an Andruav Phone
======================

``de_perceive`` also runs inside the Andruav app with the ``onnx`` or the
``litert`` backend. On the reference phone the module processed about 9.5
frames each second, with a capture-to-result time of about 144 ms. See
:ref:`andruav-de-native`.

|

For Developers
==============

* **Repository**: ``droneengage_yolo_ai_generic``
* **Language**: C++17
* **Binary**: ``bin/de_perceive``
* **Build**: ``cmake -S . -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build -j``
* **RKNN models**: ``tools/rknn_export/`` makes ``.rknn`` files from the
  ONNX models (run it on an x86 host).
* **Messages**: ``1076`` (AI action), ``1077`` (AI status) to and from the
  GCS, and ``6546`` (observations) between the modules only.

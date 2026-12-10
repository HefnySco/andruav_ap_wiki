.. _de-rpi-image-tools-configurator:

DE Configurator
===============

The **DE Configurator** page makes module configuration files from a form.
You do not have to write JSON by hand.

.. image:: ./images/de_2026_12/cockpit_de_configurator.png
   :alt: DE Configurator page with the configuration selector and the generated JSON
   :align: center

----

How to Use It
-------------

#. In **Select Configuration**, select a template: ``de_comm`` or
   ``de_mavlink``.
#. Fill in the fields of the form.
#. Read the result in **Generated JSON**. It changes when you change a field.
#. Click **Copy** to copy the JSON. Or type a file name and click
   **Save Config**. The browser downloads the file to your computer.

.. important::

   The page makes a configuration file or a part of it. It does not change
   the module configuration on the unit. Put the JSON into the module
   configuration file (for example with the :ref:`File Navigator
   <de-rpi-image-tools-navigator>`), then restart the module.

For the flight controller connection, use :ref:`DE MAVLink Config
<de-rpi-image-tools>` instead. It sets only the MAVLink connection.

# DroneEngage Camera Module

<iframe width="560" height="315" src="https://www.youtube.com/embed/Q-OyRnisq8U" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>


DroneEngage provides comprehensive camera management capabilities, enabling simultaneous image capture, video recording, and video streaming across multiple cameras.

With proper configuration, the camera data connection can operate independently of the main connection, ensuring reliable and uninterrupted streaming.



<iframe width="560" height="315" src="https://www.youtube.com/embed/VgB98DvSreg" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>


Multiple boards can be connected within the same DroneEngage unit, with each board running its own de_camera module and connected to different cameras. For example, a Raspberry Pi 5 and an NVIDIA board can each be connected to separate cameras on the same drone.

<div class="admonition note">
<p class="admonition-title">Important</p>
<p>More information about setting camera names can be found in the <a href="scenarios/de-camera-names.html">Camera Names</a> scenario.</p>
</div>


## Camera Path on New Images: de_capture

On new Raspberry Pi images, `de_camera` does not open the camera itself. The
[Capture Module (de_capture)](de-module-capture) opens each camera one time
and shares the raw frames over the **frame bus**. `de_camera` reads the
`stream` channel. At the same time, the tracker, the AI and the precision
landing read their own channels from the same cameras.

![de_camera frame sources: frame bus or V4L2 device](images/de_2026_12/de_camera_sources.svg)

Each entry in `camera_list` selects its source. One `de_camera` can mix the
two sources:

```json
"camera": {
    "frame_bus_socket_dir": "/tmp/de_capture",
    "camera_list": [
        { "name": "CAM1", "source": "framebus",
          "frame_bus_channel": "stream", "key": "cam_0" },
        { "name": "CAM2", "device_num": 2, "key": "cam_1" }
    ]
}
```

- `source: "framebus"` reads a de_capture channel. `frame_bus_channel`
  gives the channel name.
- An entry with `device_num` reads a V4L2 device (the legacy path).
- The `name` is the title of the video in the WebClient.

The packaged configuration of the image already uses the frame bus. To select
the video cameras without editing a file, use the
[DE Cameras](de-rpi-image-tools-cameras) page of the admin interface.

## Video Quality from the WebClient

The **Video quality** dialog of the WebClient sets:

- the **Stream quality**: Low, Medium or High / Native,
- the **Tracker / AI rate** in frames per second,
- the **Advanced native camera mode**: the width, the height and the frame
  rate of the camera. **Restart camera** applies it. The video modules
  connect again by themselves.

![WebClient video quality dialog](images/de_2026_12/webclient_video_quality_dialog.png)

## Recording

The recording uses the same encoder as the stream. The module does not start
an `ffmpeg` process for a recording.

## Related Modules

- [AI Detection Module (de_perceive)](de-module-perceive)
- [Visual Tracker Module (de_tracker)](de-module-tracker)
- [Precision Landing Module (de_precland)](de-module-precland)
- [Thermal Camera Module (de_ir_camera)](de-module-thermal)

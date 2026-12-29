## Hi, I'm Greg

My projects here are motivated by self-hosting and general curiosity. Most are open tooling for running mainline Linux on ARM boards, largely Rockchip: building images, flashing devices and running models on the NPU. The Rust tools and libraries fill gaps where existing tools didn't meet a project's requirements. I hope these projects prove useful beyond my homelab.

### Rocket NPU

Open source inference on the NPU in Rockchip's RK3588 and RK3576, built on the mainline `rocket` kernel driver. The framework backends share one userspace driver library, which can also run on the vendor kernel.

<p>
<a href="https://github.com/gregordinary/ggml-rocket"><picture><source media="(prefers-color-scheme: dark)" srcset="cards/ggml-rocket-dark.svg"><img src="cards/ggml-rocket-light.svg" alt="ggml-rocket: A ggml backend that runs llama.cpp and whisper.cpp workloads on the NPU" width="49%"></picture></a>
<a href="https://github.com/gregordinary/rocket-userspace"><picture><source media="(prefers-color-scheme: dark)" srcset="cards/rocket-userspace-dark.svg"><img src="cards/rocket-userspace-light.svg" alt="rocket-userspace: The userspace driver library that the framework backends use to reach the NPU" width="49%"></picture></a>
</p>

<p>
<a href="https://github.com/gregordinary/ort-rocket"><picture><source media="(prefers-color-scheme: dark)" srcset="cards/ort-rocket-dark.svg"><img src="cards/ort-rocket-light.svg" alt="ort-rocket: An ONNX Runtime execution provider, mainly for vision models" width="49%"></picture></a>
<a href="https://github.com/gregordinary/tflite-rocket"><picture><source media="(prefers-color-scheme: dark)" srcset="cards/tflite-rocket-dark.svg"><img src="cards/tflite-rocket-light.svg" alt="tflite-rocket: A TensorFlow Lite delegate for object detection in applications like Frigate" width="49%"></picture></a>
</p>

<p>
<a href="https://github.com/gregordinary/rknpu-submit"><picture><source media="(prefers-color-scheme: dark)" srcset="cards/rknpu-submit-dark.svg"><img src="cards/rknpu-submit-light.svg" alt="rknpu-submit: Runs the same NPU software on the vendor kernel that most Rockchip images ship" width="49%"></picture></a>
<a href="https://github.com/gregordinary/rockchip-npu-notes"><picture><source media="(prefers-color-scheme: dark)" srcset="cards/rockchip-npu-notes-dark.svg"><img src="cards/rockchip-npu-notes-light.svg" alt="rockchip-npu-notes: Reference notes on the NPU hardware and how to program it" width="49%"></picture></a>
</p>

<details>
<summary>NPU Project Relationships</summary>

```mermaid
flowchart TB
  ggml["ggml-rocket<br/>llama.cpp · whisper.cpp"]
  ort["ort-rocket<br/>ONNX Runtime"]
  tfl["tflite-rocket<br/>TFLite · Frigate"]
  rus["rocket-userspace<br/>librocketnpu"]
  ggml & ort & tfl --> rus
  rus -->|mainline kernel| rocket["rocket DRM-accel driver"]
  rus -->|vendor BSP kernel| rkn["rknpu-submit"]
  rkn --> rknpu["rknpu driver"]
  pat["patches"] -. clock + latency .-> rocket
  rocket & rknpu --> npu[("RK3588 · RK3576 NPU")]
  notes["rockchip-npu-notes"] -. documents .-> npu
```

</details>

---

### Boards and Firmware

Image building, flashing and hardware documentation for running mainline Linux and OpenWrt on single-board computers, laptops and routers.

<dl>
<dt><a href="https://github.com/gregordinary/boot2deb"><b>boot2deb</b></a></dt>
<dd>Builds bootable Debian images for single-board computers, laptops and TV boxes from layered config files.</dd>
<dt><a href="https://github.com/gregordinary/pyrographer"><b>pyrographer</b></a></dt>
<dd>Flashes, backs up and recovers embedded devices, from the command line or a desktop application.</dd>
<dt><a href="https://github.com/gregordinary/gl-be3600-firmware"><b>gl-be3600-firmware</b></a></dt>
<dd>An unofficial OpenWrt build for the GL.iNet GL-BE3600 (Slate 7) travel router.</dd>
<dt><a href="https://github.com/gregordinary/device-ref"><b>device-ref</b></a></dt>
<dd>Hardware reference for porting mainline Linux and OpenWrt, with each claim graded by its evidence.</dd>
<dt><a href="https://github.com/gregordinary/patches"><b>patches</b></a></dt>
<dd>Kernel, bootloader and media patches used across these projects.</dd>
</dl>

---

### Rust Tools and Libraries

Command-line tools and libraries for building filesystem images, sandboxes and Debian packages in userspace, without root privileges.

<dl>
<dt><a href="https://github.com/gregordinary/ferrosys"><b>ferrosys</b></a></dt>
<dd>Creates and reads Linux, Windows and macOS filesystem images, with reproducible output.</dd>
<dt><a href="https://github.com/gregordinary/ferroday-cage"><b>ferroday-cage</b></a></dt>
<dd>Runs commands in an isolated Linux environment, and can set up a Debian, Alpine or Gentoo root filesystem for them.</dd>
<dt><a href="https://github.com/gregordinary/src2deb"><b>src2deb</b></a></dt>
<dd>Builds Debian packages from source in a clean sandbox, starting with the COSMIC desktop.</dd>
</dl>

#### Libraries

Dependency-free libraries in safe Rust, used by ferroday-cage and available separately on crates.io.

<dl>
<dt><a href="https://github.com/gregordinary/ferrata"><b>ferrata</b></a></dt>
<dd>Resolves Alpine package dependencies the way <code>apk</code> does.</dd>
<dt><a href="https://github.com/gregordinary/irongall"><b>irongall</b></a></dt>
<dd>Verifies OpenPGP signatures, such as those on Debian package archives.</dd>
<dt><a href="https://github.com/gregordinary/ferrotape"><b>ferrotape</b></a></dt>
<dd>Reads and writes tar archives, and is designed for untrusted input.</dd>
<dt><a href="https://github.com/gregordinary/file-acl"><b>file-acl</b></a></dt>
<dd>Reads, validates and writes POSIX access control lists.</dd>
</dl>

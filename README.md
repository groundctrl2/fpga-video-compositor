# FPGA Video Compositor
A SystemVerilog-based FPGA video compositor designed to combine up to four independent video sources into a single output stream with configurable screen layouts.

The project is initially developed and verified entirely through simulation using Python, cocotb, and an RTL simulator, with the intention of supporting physical FPGA hardware in the future.

## Project Objectives
- Support up to four independent RGB24 video inputs.
- Combine video sources using predefined screen layouts.
- Implement frame buffering and synchronization.
- Implement nearest-neighbor scaling and aspect-ratio preservation.
- Support independent input clock domains.
- Enable layout switching at frame boundaries to prevent tearing.
- Verify functionality through automated simulation and pixel-level comparisons.

## Architecture
The compositor operates on decoded RGB24 pixel data and video timing signals, representing the interface downstream of an HDMI receiver and upstream of an HDMI transmitter.

During simulation, Python and cocotb replace the physical HDMI interfaces.

## Project Scope

### In Scope
- Video-to-RGB24 conversion using Python and FFmpeg.
- SystemVerilog video processing and compositing.
- Frame buffering, scaling, and synchronization.
- One-, two-, three-, and four-source screen layouts.
- Clock-domain crossing.
- Video output reconstruction.
- Automated testing and continuous integration.

### Out of Scope
- Physical HDMI receiver and transmitter implementation.
- Physical FPGA deployment and timing closure.
- Microcontroller integration.
- Audio processing and HDCP.
- Physical memory bandwidth and hardware latency validation.

## Project Status
Early development — repository initialization and video input conversion.

## License
This project is licensed under the MIT License. See the LICENSE file for details.

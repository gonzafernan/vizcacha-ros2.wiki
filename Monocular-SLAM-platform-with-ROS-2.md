# Onboard computer configuration

## Onboard computer hardware
As onboard computer a Raspberry Pi 5 was used. It is a compact single-board computer featuring a 64-bit quad-core Arm Cortex-A76 processor running at 2.4 GHz, delivering up to 2–3x the performance of the Raspberry Pi 4. It includes 4GB or 8GB LPDDR4X RAM options, dual 4Kp60 HDMI outputs, a PCIe 2.0 lane via FPC connector, USB 3.0 and USB 2.0 ports, Gigabit Ethernet, and support for microSD or NVMe boot. Additional features include dual camera/display interfaces, a real-time clock (RTC) with battery backup support, and enhanced power management via a new RP1 I/O controller.

Raspberry Pi 5 documentation: https://datasheets.raspberrypi.com/rpi5/raspberry-pi-5-product-brief.pdf

## Onboard computer software

The OS used is Raspberry Pi OS (64-bit). It is the official Debian-based operating system optimized for Raspberry Pi hardware. Built on Debian Bookworm, it supports 64-bit ARMv8 architecture, enabling access to the full memory space and improved performance on newer Raspberry Pi models (e.g., Pi 3, 4, and 5). The OS includes a lightweight PIXEL desktop environment, essential development tools, and GPIO libraries for hardware interfacing. It is designed for stability, low resource usage, and long-term support.

Raspbian OS documentation: https://www.raspberrypi.com/software/operating-systems/

The software for the project is based on Docker. Hence it's installation is required. It can be done following the official documentation: https://docs.docker.com/engine/install/debian/

After its installation the user should be added to the docker group for Docker to have access without `sudo`:
```bash
sudo usermod -aG docker $USER
```

The group change only takes effect after log out and log back in so reboot is required.
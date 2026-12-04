# Sytem Monitoring Platform
This is a simple system monitor to see real-time usage statistics for different components.

![Appication](/SystemMonitoringApplication.png)

## Description
The system monitor is an ImGUI application. It shows the real-time usage statistics for the CPU and RAM. The statistics are shown in both text format and plotted on graphs.

## Download
Download the latest version from [GitHub Releases](https://github.com/ReyanshS11/System-Monitoring-Platform/releases)

## Supported Components
- CPU Usage
- Total RAM
- Available RAM
- Used RAM

## Supported Operating Systems
- Linux
- Windows

## Dependencies
- Dear ImGUI
- ImPlot
- GLFW
- OpenGL
- C++20

    ### Installing Dependencies for Windows
    No seperate installation of dependencies is required.

    ### Installing Dependencies for Linux
    The Linux release requires:
    - OpenGL (libGL.so.1)
    - OpenGL GLX (libGLX.so.0)
    - OpenGL dispatch (libGLdispatch.so.0)
    - X11 (libX11.so.6)
    - XCB (libxcb.so.1)
    - X11 authentication (libXau.so.6, libXdmcp.so.6)
    - GNU C++ standard library (libstdc++.so.6)

    On Ubuntu/Debian, install the required runtime packages with:

        sudo apt update

        sudo apt install libgl1 libglx0 libx11-6 libxcb1 libxau6 libxdmcp6 libstdc++6

## Installation and Usage
1. Download the relase for your OS
2. Unzip the files
3. Run the application

## Project Structure
    System-Monitoring-Platform/
    ├── .github/
    │   └── workflows/
    ├── .vscode/
    ├── src/
    │   ├── CPU/
    │   │   ├── cpu.h
    │   │   ├── windows.cpp
    │   │   └── linux.cpp
    │   ├── memory/
    │   │   ├── memory.h
    │   │   ├── windows.cpp
    │   │   └── linux.cpp
    │   ├── system/
    │   │   ├── system_info.h
    │   │   └── system_info.cpp
    │   └── main.cpp
    ├── CMakeLists.txt
    ├── vcpkg.json
    ├── build-all.bat
    ├── README.md
    ├── .gitignore
    └── SystemMonitoringApplication.png
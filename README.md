

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,100:0f2027&height=250&section=header&text=Hi%20there,%20I'm%20Parth%20Patel&fontSize=42&fontColor=58A6FF&animation=twinkling&fontAlignY=38" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?size=25&duration=3000&color=58A6FF&center=true&vCenter=true&width=850&lines=Robotics+%7C+Embedded+Systems+%7C+ROS+2;AI%2FML+%7C+Computer+Vision+%7C+Autonomous+Systems;Electronics+%26+Computer+Engineering+Student;Building+at+the+Intersection+of+Software+%2B+Hardware" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/📍-India-58A6FF?style=flat-square" />
  <img src="https://img.shields.io/badge/🎓-Electronics%20%26%20Computer%20Engineering-58A6FF?style=flat-square" />
  <img src="https://img.shields.io/badge/🤖-Robotics%20%26%20Embedded%20Systems-58A6FF?style=flat-square" />
</p>

---

## 👋 About Me

I'm a second-year Electronics & Computer Engineering student interested in building intelligent systems at the intersection of **robotics, embedded software, and AI**. I enjoy working close to the hardware—from low-level firmware and processor architecture to autonomous systems, perception, and the software that connects them.

- 🤖 **Currently working on:** Autonomous search-and-rescue drone software with the Odyssey Club's Space Rovers & Drones Team for NIDAR.
- ⚙️ **Low-level systems:** Developing TinyRT, a bare-metal kernel prototype for ARM Cortex-M3.
- 🔧 **Embedded systems:** Working on ESP32 flight-control firmware and a bootloader/OTA firmware-update workflow.
- 🧠 **Exploring:** Applied machine learning, computer vision, state estimation, and SLAM for robotics.
- 🎯 **Long-term goal:** Build capable autonomous robotic and embedded systems.

---

## 🛠️ Tech Stack

### Programming Languages

<p align="left">
  <img src="https://skillicons.dev/icons?i=c,cpp,python,java,javascript" />
</p>

### Robotics, Embedded Systems & Hardware

<p align="left">
  <img src="https://skillicons.dev/icons?i=ros,arduino,linux" />
  <img height="48" src="https://cdn.simpleicons.org/espressif/E7352C" title="Espressif / ESP32" />
  <img height="48" src="https://cdn.simpleicons.org/platformio/F5822A" title="PlatformIO" />
</p>

**Technologies:** ROS 2, ESP32, ARM Cortex-M, FreeRTOS, PlatformIO, Raspberry Pi, Jetson, Pixhawk, MAVLink, Gazebo, PID control, IMU integration, PWM, I2C, SPI, UART, WebSockets, GNU Arm Embedded Toolchain, GDB, and QEMU.

### AI, Machine Learning & Computer Vision

<p align="left">
  <img src="https://skillicons.dev/icons?i=tensorflow,sklearn" />
  <img height="48" src="https://cdn.simpleicons.org/jupyter/F37626" title="Jupyter Notebook" />
  <img height="48" src="https://cdn.simpleicons.org/pandas/150458" title="Pandas" />
  <img height="48" src="https://cdn.simpleicons.org/numpy/013243" title="NumPy" />
</p>

**Technologies:** NumPy, Pandas, scikit-learn, TensorFlow, data preprocessing, neural networks, model evaluation, YOLO-based detection, and computer vision. Currently building deeper mathematical foundations in machine learning and exploring applications in autonomous systems.

### Web & Backend Development

<p align="left">
  <img src="https://skillicons.dev/icons?i=nodejs,express,mongodb,react,redux,html,css,tailwind,vite" />
  <img height="48" src="https://cdn.simpleicons.org/jsonwebtokens/000000" title="JWT" />
</p>

**Technologies:** MERN stack, REST APIs, JWT authentication, Redux Toolkit, RTK Query, and Tailwind CSS.

### Tools & Platforms

<p align="left">
  <img src="https://skillicons.dev/icons?i=git,github,vscode,postman,vercel,linux,ubuntu" />
</p>

---

## 🚀 Featured Projects

### 🚁 NIDAR — Autonomous Search-and-Rescue Drone

**Odyssey Club · Space Rovers & Drones Team**  
**Status: In Progress**

Developing the robotics software stack for an autonomous search-and-rescue drone as part of the Odyssey Club's Space Rovers & Drones Team.

- Working on a modular ROS 2 architecture covering bringup, sensor integration, teleoperation, MAVLink communication, and perception.
- Developing the communication and control interfaces between the companion computer, flight controller, and supporting systems.
- Exploring LiDAR-based mapping, SLAM, and YOLO-based human detection for search-and-rescue scenarios.
- Working toward integrating onboard sensing, including visual and thermal data, into the autonomy pipeline.

**Technologies:** ROS 2 Jazzy · C++ · Python · MAVLink · ESP32-C3 · LiDAR · Gazebo · YOLO · SLAM

### ⚙️ TinyRT — Bare-Metal Kernel for ARM Cortex-M3

**Status: Core integration and testing completed; documentation and v1 release finalization underway**

Developing a small bare-metal kernel prototype to understand processor architecture, interrupts, task management, and real-time scheduling at a low level.

- Built the foundation around custom startup code, a linker script, and an exception vector table.
- Worked on task control blocks, per-task stacks, and initial task-context construction.
- Implemented the kernel's exception-based scheduling approach using SysTick, SVC, and PendSV.
- Developed and tested the Cortex-M3 target using QEMU's MPS2 AN385 machine and GDB.
- Focused on keeping the kernel modular, with clear boundaries between architecture-specific code and kernel services.

**Technologies:** C · ARM Cortex-M3 · ARM Assembly · GNU Arm Embedded Toolchain · Linker Scripts · SysTick · NVIC · QEMU · GDB

### 🛸 `drone_firmware` — ESP32 Quadcopter Firmware

**Status: In Development**

Developing modular embedded firmware for an ESP32-based quadcopter, focused on flight-control logic, sensor processing, and reliable motor control.

- Working on IMU data acquisition and attitude-estimation components.
- Implementing PID-based stabilization and PWM motor-control output.
- Organizing firmware into modules for sensing, attitude, motors, communication, telemetry, safety, and failsafe handling.
- Using FreeRTOS tasks to separate flight-control and communication responsibilities.
- Developing a WebSocket-based control and telemetry interface.

**Technologies:** ESP32 · C/C++ · FreeRTOS · PlatformIO · IMU · PID Control · PWM · WebSockets

### 🔄 ESP32 Bootloader & OTA Firmware Update System

**Status: OTA Update In Progress**

Building an ESP32 firmware-management workflow that supports bootloader-based startup and wireless firmware updates.

- Implemented the bootloader component as part of the firmware workflow.
- Developing Over-the-Air (OTA) update functionality to enable firmware deployment without requiring a physical USB connection.
- Exploring firmware update and boot flow as part of a maintainable embedded-device lifecycle.

**Technologies:** ESP32 · Embedded C/C++ · PlatformIO · Firmware Management · OTA

### 🩺 Smart Health Band & Emergency Response System

**Achievement: First Prize — College Project**

An ESP32-based wearable health-monitoring prototype connected to a web dashboard for live readings, alerts, and AI-assisted summaries.

- Built an ESP32-C3 prototype using a MAX30100/MAX30102 pulse-oximetry sensor to collect pulse-rate and SpO₂ readings.
- Integrated an OLED display and buzzer for local feedback and alerts.
- Developed a React dashboard for live-vitals visualization, rule-based abnormality alerts, and SOS event logging.
- Connected the system to a backend for data handling and integrated Google Gemini to generate readable summaries and emergency messages.

**Technologies:** ESP32-C3 · MAX30100/MAX30102 · OLED · React · Node.js · Express.js · MongoDB · REST APIs · Google Gemini API

[GitHub Repository](https://github.com/parthp-labs/Health-Band) · [Live Demo](https://health-band-eosin.vercel.app/)

### 🧩 Mini Shell — Unix-Style Shell in C

A lightweight command-line shell built in C to explore process management and core Unix/POSIX concepts.

- Implemented command parsing, pipelines, and input/output redirection.
- Used POSIX process-management calls such as `fork()`, `exec()`, and `wait()`.
- Added built-in commands including `cd`, `exit`, and `pwd`.

**Technologies:** C · POSIX System Calls · Processes · Pipes · Unix/Linux

---

## 🎓 Education & Certifications

- **B.Tech — Electronics & Computer Engineering**, KJ Somaiya School of Engineering (Expected 2029)
- **CGPA:** 9.3/10
- **CS50: Introduction to Computer Science** — Harvard (2025)
- **Full Stack Web Development** — Udemy (2025)

---

## 📊 GitHub Stats

<p align="center">
  <img width="100%" src="https://streak-stats.demolab.com?user=parthp-labs&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</p>

<p align="center">
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=parthp-labs&theme=tokyonight" alt="Profile details" />
</p>

---

## 📫 Connect With Me

<p align="left">
  <a href="https://www.linkedin.com/in/parth-patel-31431436b/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:parthp.tech@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://github.com/parthp-labs" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p>

- 🔗 LinkedIn: [linkedin.com/in/parth-patel-31431436b](https://www.linkedin.com/in/parth-patel-31431436b/)
- 📧 Email: [parthp.tech@gmail.com](mailto:parthp.tech@gmail.com)
- 💻 GitHub: [github.com/parthp-labs](https://github.com/parthp-labs)


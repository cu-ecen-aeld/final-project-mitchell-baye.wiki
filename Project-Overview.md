### Overview
***
This project's goal is two fold; to incorporate what I have learned over the past number of weeks from these series of courses centered around the embedded yocto Linux build system, and to make a device that plays sounds of a fireplace for my wife and I's electric fireplace. At the completion of the project, I should have a simple raspberry pi system running a yocto installation that will be able to play, stop, skip, and change the volume remotely.

### Target Build System
<img width="680" height="390" alt="dfplayer_rf_project_overview_no_host" src="https://github.com/user-attachments/assets/a1d5c452-4569-4f5d-a2b6-58af6d93828a" />

***
This project will incorporate yocto as the build system.

### Hardware Platform
***
I will be using a Raspberry Pi 4 Model B as the main hardware platform.
[Product Page](https://www.amazon.com/dp/B07XTRK8D4?ref=ppx_yo2ov_dt_b_fed_asin_title)

DFPlayer [Product Page](https://wiki.dfrobot.com/dfr0299/)
### Open Source Projects Used
***
There are no plans to use an outside open source project beyond what has been used already from the yocto package.

### Previous Discussed Content
***
The topics centered around building up and expanding a yocto build system will be the main source of content I will be using over the course of this project. I also plan on using the aesdSocket assignments for varies needs of communication in the kernel driver.

### New Content
***
Using the DFPlayer, I will be incorporating GPIO communication between the kernel and the module. I also plan on using an IR receiver and emission to act as the remote controller for the project. The IR receiver will be connected to the Raspberry Pi, while the IR emission module will be a separate component.

### Shared Material
***
The plan is to rely on previous course content for the structure of the project. The AESDSocket assignments are expected to be a contributing factor in the final project.

### Source Code Organization
***
Yocto Build repo <Link to be made>
Application Drivers <Link to be made>

### Team Project Members
***
I am completing this project on my own

### Schedule Page
***
[Schedule Page](https://github.com/cu-ecen-aeld/final-project-mitchell-baye/wiki/Schedule-Page)
### Project Page
***
Project Page linked [here](https://github.com/users/mitchell-baye/projects/1/views/1)
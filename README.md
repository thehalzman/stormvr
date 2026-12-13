StormVR

An open-source smartphone-based VR solution.

StormVR is an independent project originally developed by OLUKE, designed to turn conventional smartphones into accessible virtual reality devices without requiring a dedicated VR headset.

This fork is maintained by TheHalzman, with a focus on software development, platform compatibility, and technical improvements.

Project Architecture

Android Client

Android application responsible for smartphone-side VR functionality and communication with the host system.

* SteamVR hand tracking configuration for Blade & Sorcery

iOS Client

Native iOS client featuring:

* 3DoF and 6DoF head tracking
* Hand gesture recognition
* UDP-based controller mode
* SteamVR monitor streaming during tracking

Build instructions, host configuration and IPA export

Windows Driver

Windows system driver responsible for communication and integration between the StormVR client and the host computer.

DroidDeck Driver

Provides StormVR controller compatibility with DroidDeck, allowing smartphones to operate as input devices for PC VR applications without requiring a dedicated VR headset.

ESP32 Firmware

Embedded firmware for ESP32-based motion controllers and peripheral hardware.

Development Status

StormVR is currently under active development and should be considered experimental software.

Certain features may be incomplete, and compatibility, tracking accuracy, stability, and performance may vary depending on the hardware and software configuration.

Maintainers and Credits

* OLUKE — Original creator and upstream developer.
* TheHalzman — Fork maintainer and software developer.

Upstream Project

github.com/oluke0f-art

Support the Original Developer

Support OLUKE via LivePix

License

StormVR is licensed under the GNU Affero General Public License v3.0 (AGPL-3.0).

Modification, distribution, and use of the source code are permitted under the terms of this license.

See LICENSE for the complete license text.

⸻

Originally developed by OLUKE. Fork maintained by TheHalzman.

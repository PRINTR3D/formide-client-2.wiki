To allow functionality that is deeply embedded into the operating system that Formide client is running on, we’re using special native implementations per platform. This allows us to make features like Wi-Fi and over-the-air updates integrate seamlessly into the user workflow.

At the moment of writing, we have implemented this for The Element (our custom hardware platform designed for wireless 3D printing) and MacOS (for development purposes). We are also working on Wi-Fi and update functionality for Raspberry Pi.

The native API also allows 3D printer manufacturers to implement hardware specific functionality for the Formide client on top of their own hardware stack. They can do this by adding a specific module for the Formide client that exposes a web API, does logic and connects to a native implementation. For example working with RFID or NFC chips is a possibility.

To select a native implementation when running Formide client, you can add an environment variable named `OS_IMPLEMENTATION`. The value of this parameter should be the name of one of the available implementations in the `/src/implementations` directory of the Formide client project, or you can fork the repository and add your own implementation. These changes should be merged back into the main branch of the client via pull request given the projects licensing.

The default native implementation used is `the_element`. On The Element, we’ve added this environment variable to our systemd service configuration, but you are free to add it anywhere you like. We recommend using `systemd` when running Formide client in any production environment.


## Wi-Fi
Wi-Fi functionality is handled via a native implementation. The client has an HTTP API and internal abstraction layer to deal with Wi-Fi networking, and the native implementation executes these requests on the underlying OS. For example, on Linux you can use `wpa_supplicant` to control the Wi-Fi state.

## OTA updates
Over-the-air updates are also a native implementation. The Element features full firmware updates by using an Android-like OTA system where a reboot is done into a recovery filesystem that pulls the update image and flashes it on the main filesystem. The native implementation of OTA updates on The Element finds the URL to pull the update image from and tells the OS to reboot into recovery mode.

A second type of implementation would be partial updates where the new files are downloaded in the main filesystem itself and are just applied using rsync before rebooting. This has some downsides however, for example a failed update can brick your system for good.

When implementing Formide client on your own 3D printer, you need to take care of OTA updates. Leaving out OTA updates would prevent customers from receiving updates of Formide client and eventually compatibility with the Formide cloud platform.
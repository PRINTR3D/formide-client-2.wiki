Welcome to the formide-client-2 wiki!

The Formide client is an IoT client that works as a stand alone 3D printing server as well as connection to the Formide cloud platform. It is written in Node.js, making it easy for developers to get started with on their own devices or add functionality.

## Installation
To install Formide client on your Raspberry Pi (or similar ARM devices like Beagle Bone and CHIP), follow [this detailed installation guide on GitHub](https://github.com/PRINTR3D/formide-client-2/wiki/Installation).

Formide client is also available on [Docker](https://store.docker.com/community/images/printr/formide-client), so it can be ran on any device with an x86 (Intel) processor. Because of to Docker's great virtualisation, it will work on Linux, MacOS and Windows.

## APIs
The Formide client houses multiple APIs for developers to build upon.

* The local [HTTP API](https://github.com/PRINTR3D/formide-client-2/wiki/http-api) allows controlling local printer control and resource management.
* The client exposes a local version of the Formide [RTM API](https://developers.formide.com/docs/get-started).
* To extend the functionality of Formide client on other hardware stacks you can use the [Native API](https://github.com/PRINTR3D/formide-client-2/wiki/native-api).
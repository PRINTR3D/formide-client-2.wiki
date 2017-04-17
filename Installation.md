Installing the Formide client on your own device can be done with just a few commands in just 10 minutes. Formide client is built in Node.js, a modern, event based language that is perfect for distributed Internet of Things solutions.

> Custom installation of Formide client requires knowledge about Raspberry Pi (or similar devices) and basic Linux. If you're looking for an out-of-the-box solution, please try [The Element](https://printr.com/the-element).

## Compatibility
The Formide client is compatible with ARM based devices such as Raspberry Pi or Beagle Bone Black. Formide client contains pre-built binaries for our slicing engine Katana and drivers to communicate with a wide range of 3D printers. To get started, make sure your device has an internet connection and enough disk space left (we recommend 2GB) to finish the installation prodecure.
You also need to be able to log into a terminal as root user. If you're not sure how to set up your Raspberry Pi correctly, you can follow [this guide](http://thisdavej.com/beginners-guide-to-installing-node-js-on-a-raspberry-pi/).

## Installation
Installing the client on Raspberry Pi or other compatible devices can be done by running our install script. To do this, you only need to run a single command:

``` bash
curl -o- https://raw.githubusercontent.com/PRINTR3D/formide-client/master/scripts/install_raspberry_pi.sh | bash
```

> The script might prompt you to enter your sudo password to install some dependencies. Make sure you know the root password of your device!

> Depending on how fast your device is, installation can take a while. Unless you explicitly get an error, don't worry!

## Running Formide client
Now that we have everything installed, we can run the Formide client. Since we installed the package globally (-g) in the previous step, a command becomes available to start the client:

``` bash
export NODE_ENV=production
formide-client
```

Just type this into your terminal and the client will start. The first time you start it, it will create the needed folders and files to store your user data (in `~/formide`). After the client is started, you can log in to the local web interface through your device's IP address, port 8080 (for example 127.0.0.1:8080).

> Not sure what your device's IP address in your local network is? You can check it out by running `hostname -I`.

## Cloud
To connect your device to the Formide cloud platform you need to do 2 things: get your MAC address whitelisted and connect the device to your Formide account. To whitelist your device, please send an email to hello@formide.com. We typically respond the same or next working day.

The second part is connecting the device to your account. To do this, go to the local web interface (running on port 8080 on the IP address of your device, for example 127.0.0.1:8080). Here you will be presented with a start page where you can choose between connecting to Formide and using the local login system. On the connect page, click on 'Connect' to be redirected to Formide.com. This redirect contains a code that Formide picks up to connect the device to your account. And that's all! You can now enjoy cloud 3D printing using Formide and your Raspberry Pi.

![Local Connect](https://files.readme.io/adf3462-local_connect.png)

## Auto boot
Please read the [auto boot setup guide](https://github.com/PRINTR3D/formide-client-2/wiki/Raspberry-Pi-autoboot)

## Webcam
Please read the [webcam setup guide](https://github.com/PRINTR3D/formide-client-2/wiki/Raspberry-Pi-webcam).
Formide client exposes a local HTTP API endpoint to retrieve logs of the communication between the printer firmware and drivers. These logs can tell a lot about why a certain printer might not be working, or simply allow you to verify the behaviour of the printer. The following steps explain how to get access to these logs.

## Find your local IP address
When your device is connected to your home or office Wi-Fi, it will have a local IP address. If your device is also connected to Formide, the local IP address will be shown on the device info page. If you do not have your device connected, you can use tools like LanScan or another network scanner to see which devices are in your network and which IP address they have. Most network scanners tell in their interface what type of device it is. For example The Element will say it's a Texas Instruments (TI) Wi-Fi chip.

## Find your printer's USB port
The second piece of information needed is the USB port that your printer is connected to. You can find a list of your printers at the following URL:

```
http://YOUR_IP_ADDRESS:1337/api/printer
```

Notice that each of the entries in this JSON formatted has a field `path`. That path is needed in the next step.
More information on this endpoint can be found at https://printr3d.github.io/formide-client-2/#api-Printer-GetApiPrinter. The path should look something like `%2Fdev%2FttyUSB0`. As you might have noticed, it is simply an URL encoded version of the USB port. The encoding is needed to use it in URLs, also in the next step.

## Navigate to the logs URL
Now that we have the local IP address, we can use it to get access to the logs. To see the latest 100 log entries for a connected printer, type the following into your browser URL bar:

```
http://YOUR_IP_ADDRESS:1337/api/printer/YOUR_PRINTER_PATH/logs
```

The result of this endpoint is another JSON formatted response containing a field `logs`. This is a string, separated by new line characters. You can copy the contents and format them however you need to.

If you send these logs to us for debugging purposes, you can simply copy the whole response into your email.
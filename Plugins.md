Formide client supports plugins to add additional functionality depending on implementation needs.
For example, the Felix Pro Touch series can switch between the touchscreen Element and an USB
host controller on the side of the printr. A plugin was created to allow switching using GPIO
and custom hardware. Plugins must be stored in the `src/plugins/bundled` or the `~/formide/plugins`
directories in order to be loaded. At the moment, hot-loading plugins using a UI is not supported.

## Printr plugins
This is a list of plugins for Formide client created by Printr:

* [USB drive support](https://github.com/PRINTR3D/formide-client-usb-drive)
* [Debug logs reader](https://github.com/PRINTR3D/formide-client-log-reader)
* [GPIO control switch](https://github.com/PRINTR3D/formide-client-gpio-control-mode)
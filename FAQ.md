### How do I change the wireless network name or password?

Modify the WiFi SSID and password in the `settings.toml` file present in the root of the `CIRCUITPY` drive.

### How is the binary release different from developer setup?

The binary release has the web files minified and embedded inside the `code.py` file. There is no static directory. Although this saves some space in terms of flash memory, it makes it difficult to customize the UI or functionality.

If you wish to style the UI different or add extra functionality to the code, please follow the [developer setup](https://github.com/lavafroth/pwnpi-amora/wiki/Developer-Setup).
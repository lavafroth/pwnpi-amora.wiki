Once the Raspberry Pi Pico W board is setup either using the binary release or developer setup steps, here is how to interact with it:

### Connecting to the Pi

Connect to the newly spawned WiFi network. Default credentials are `amora`:`pwnpiamora`. If you wish to change the credentials, consult the [FAQ](https://github.com/lavafroth/pwnpi-amora/wiki/FAQ).

### Using the Web Editor

Once you are connected to the Pi, visit [192.168.4.1](http://192.168.4.1) and you should see a web editor.

The folder icon is used to collapse the payload list in the left pane.
If you click on an entry, it will be marked as the current working script and its contents will be loaded in the right text pane.
Each entry in the left pane has an `x` icon next to it which can be used to delete it.
Click on the plus icon to create a new payload. You will need to supply a new filename and **hit enter**. This will create a new empty file.

The right pane displays the contents of a payload file where you can edit it. Any edit that you make is auto-saved. There is no save button.
The syntax for the payloads is the same as ducky scripts. Check the documentation [here](https://docs.hak5.org/hak5-usb-rubber-ducky/duckyscript-tm-quick-reference).

Click on the play icon to run the current working script.

> Note: If you've typed your script into the text pane without selecting a script to work on, click on the top filename bar, type in a new name for the file, **hit enter** to save it.

The bottom terminal-like pane is supposed to show logs for `PRINT` and `REM` statements but I haven't implemented that yet. Stay tuned!
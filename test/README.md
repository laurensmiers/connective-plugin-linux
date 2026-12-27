# Troubleshoot guide

There are a few components here which may all act in an unusual way. The Connective server is usually very unclear about what is going wrong, but there are some steps you can take to figure out what happens.

## Everything installed, but website is still asking to install Connective Browser Package

If you see this message on Windows or Mac OSX it means you didn't correctly install the official Connective browser package. On Linux there are several possibilities:
- The browser plugin is not correctly installed. This is the least likely cause and it can easily be checked in your browser's addon settings.
- The `connective-backend.py` script is incorrectly installed or not running properly.
  - Verify if the nativemessaging host json file is correctly installed as `~/.mozilla/native-messaging-hosts/com.connective.signer.json` (for Firefox) or `~/.config/google-chrome/NativeMessagingHosts/com.connective.signer.json` (for Chrome).
  - The nativemessaging host json file contains the full path to the `connective-backend.py` script, verify if that is correct
  - You should be able to run the `connective-backend.py` script in a terminal window. See below how to do this and what the results should be.

## Run `connective-backend.py` in a terminal window

1. Change the directory to the test directory
2. Run `create-messages.py`
3. Run `../connective-backend.py < get_readers.txt`
4. The output should contain the reader name, e.g. `"name": "VASCO DIGIPASS 870 [CCID] 00 00"`. Copy the name to the top of `create-messages.py` and run the script again
5. You can now test any message by running `../connective-backend.py < [message]`, replacing \[message\] by one of the generated message files. The script should run without errors, in some cases a pincode will be requested on your screen or on the reader.

## Run `connective-backend.py` in a web browser

If you are confident the installation of both the browser plugin and the `connective-backend.py` script succeeded, you can test it in a browser.

1. Open the browser log using ctrl-shift-J. Please note this is different from F12 > console!
2. Open test/protocoltest.html in the web browser where you installed the Connective plugin
3. Make sure the cardreader is attached and click on _GET__READERS_. There is no need to modify the message so you can click _Send request_ right away. If the command succeeds, the reader textfield on top will be filled automatically. In case there is a failure you should look at the communication at the bottom and the browser log.
4. You can now continue to test any other message. They should all return valid data without errors in the browser log.

## Flatpak-based (Firefox) browsers

`nativemessaging-ng` does not handle browsers distributed through Flatpak.
The main problem is that the Flatpak sandbox cannot see the normal host `~/.mozilla/native-messaging-hosts/` directory.
The instructions below were tested with 'Zen Browser' (Firefox-based browser).

Install the manifest manually as follows:

1. Grant the browser access to the host `~/.mozilla` directory and allow it to spawn host processes:
   ```bash
   flatpak override --user --filesystem=~/.mozilla:rw <app-id>
   flatpak override --user --talk-name=org.freedesktop.Flatpak <app-id>
   ```
   Replace `<app-id>` with the Flatpak application ID, e.g. `app.zen_browser.zen`.

2. Create a wrapper script inside the Flatpak's persistent directory, for example `~/.var/app/<app-id>/connective-backend-wrapper.sh`:
   ```bash
   #!/bin/sh
   exec flatpak-spawn --host /path/to/connective-plugin-linux/.venv/bin/python /path/to/connective-plugin-linux/connective-backend.py
   ```
   Make sure the script is executable and adapt the paths to point to your `.venv` Python and `connective-backend.py`.

3. Place the Native Messaging manifest in the real host directory:
   ```
   ~/.mozilla/native-messaging-hosts/com.connective.signer.json
   ```
   Set the `"path"` value to the wrapper script from step 2.

4. Restart the browser, the browser should pickup this connective backend now.

## User-agent spoofing on Connective pages

The Connective installation and signing sites block Linux user agents before checking whether the plugin is installed.
If the page says **"This operating system is not supported"** or keeps prompting you to download the installer, use a user-agent switcher extension and set Firefox on Windows:

```
Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:133.0) Gecko/20100101 Firefox/133.0
```

Apply this only to the Connective domains you use (e.g. `plugin.connective.eu`).

## Bug reports

If you encounter an error which you cannot resolve using the above information, please file a bug report. Explain in which stage of the logon or signing procedure the error happened and include the output of the browser log (or the script in case you were testing in a terminal window).


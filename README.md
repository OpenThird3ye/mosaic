# Postglow

Postglow sends and receives REST API requests, much like Postman, and has extra
controls for [WLED](https://kno.wled.ge) lights. It runs on your own computer, so
it can reach lights on your local network.

This readme describes version 1.2.4. To see which version you have, choose
**Help > About Postglow**.

## Install on Windows

1. Close Postglow if it is open.
2. Unzip `postglow-setup.zip` and run `postglow-setup.exe`. You don't need
   administrator rights.
3. The file isn't signed, so Windows may warn you about an unknown publisher. If
   it does, choose **More info**, then **Run anyway**.
4. Start Postglow from the Start menu.

**To update,** follow the same steps with the new file. Your saved requests and
devices stay.

**To remove it,** open Windows Settings, then Apps. Your saved requests and devices
stay on the computer. See "Your data" below to delete them too.

Postglow opens in its own window, using Edge or Chrome. It quits a few seconds
after you close the window. For Mac and Linux, see the end of this file.

## Quick start with a WLED light

1. In the WLED panel on the right, press **Edit...** next to Device.
2. Enter a name and the IP address for each light, for example `WLED1` and
   `192.168.1.50`, then press **OK**.
3. Choose the light in the **Device** list. Postglow connects and shows its
   segments.
4. Try **Turn on**, **Brightness** or **Color**. The light changes right away.

## Control lights from the WLED panel

- **Device** chooses the light. **Find Other Lights**, in the Edit window, asks the
  lights you have listed which others they can see.
- **Segment** chooses one segment or all of them. You can also click a segment in
  the preview. Click it again to go back to all segments.
- **Preset** runs a preset stored on the light. Presets always apply to the whole
  light, not to one segment.
- **Brightness, Color, Effect, Palette, Speed and Intensity** change the chosen
  segment, or all of them.
- **Change all devices at once** sends each change to every light in your list, and
  names any light that didn't answer. The preset list shows the chosen light's
  names. The other lights run the preset with the same number.

The panel sends ordinary requests from the **Live control** tab. Look there to see
the exact JSON behind a change, or to save it as a request.

### The segment preview

Each segment has its own row, with one dot per LED. A long segment wraps onto more
lines, and past 300 LEDs the rest are given as a number. The dots show each
segment's main color and brightness, not the moving effect.

Some presets, such as a test pattern, lay temporary segments over yours. Postglow
doesn't list those as your segments. The dots show their colors, and a note gives
their IDs. The note also says when some LEDs belong to none of your segments,
because a segment may be missing.

Give your own segments names in WLED. Postglow never treats a named segment as
temporary.

## Send a request

1. Choose a ready-made request on the left, or press **New**.
2. Choose the method, such as POST or GET, and enter the URL.
3. For a POST, open the **Body** tab and choose a format.
4. Press **Send**, or Ctrl+Enter. The response appears below. Its **Sent** tab
   shows what went out.

For example, this turns on segments 0, 1 and 3 and turns off segment 2. Send it as
a POST to `http://{{wled}}/json/state`, with the body set to Raw and JSON:

    {"on":true,"bri":255,"seg":[
      {"id":0,"on":true},
      {"id":1,"on":true},
      {"id":2,"on":false},
      {"id":3,"on":true}
    ]}

- **Body formats:** raw (JSON, text, XML, HTML or JavaScript), URL-encoded form,
  form data with files, and a binary file.
- **Tidy JSON** lays out the JSON, with each WLED segment on its own line.
- **Auth tab:** basic, bearer token and API key.
- **Save** (Ctrl+S) keeps a request in the list on the left. Right-click a saved
  request to rename, duplicate or delete it.
- **History** lists your last 100 requests.
- **Settings** has the timeout, redirects and untrusted HTTPS certificates.

### Use a light's address in a request

- `{{wled}}` is the light chosen in the Device list. The ready-made requests use it,
  so they follow your choice.
- A light's name always means that light, for example `{{WLED2}}`. In the name,
  replace anything other than letters, digits, dots and dashes with `_`. A light
  called "Front door" becomes `{{Front_door}}`.
- The line under the URL shows the real address the request will go to.
- **Variables**, in the toolbar, lets you add values of your own.

## Use cURL

- **From cURL to a request:** paste the command into the URL box or the **cURL** tab.
- **From a request to cURL:** open the **cURL** tab, or press **Copy cURL**. If you
  edit the command or the request, the other one follows.
- **Shell:** choose Mac/Linux, PowerShell or Command Prompt to get the quotes that
  shell needs.
- **Quotes:** curly quotes (“ ” and ‘ ’) are changed to straight ones for you.

Good to know:

- **Send** makes the request itself, so you don't need the `curl` program.
- Options that don't affect the request, such as `-o`, are ignored. Redirects
  follow the choice in Settings, not `-L`.
- PowerShell and Command Prompt commands keep the JSON on one line, because those
  shells can't pass line breaks.
- In a Windows batch file, write each `%` as `%%`.

## If something doesn't work

- **"The variable {{wled}} has no value":** the chosen light has no address. Press
  **Edit...** in the WLED panel and enter it.
- **"No answer from..." or "Couldn't reach...":** check that the light has power,
  that the address is right, and that your computer is on the same network. Try
  opening the light's address in a web browser.
- **A color or effect doesn't show:** look for a note about temporary segments under
  the preview. A test pattern may still be on. Run the preset that ends it, or
  delete the leftover segment in WLED.
- **The installer says Postglow is still running:** close its window, wait a few
  seconds, then choose **Retry**.
- **A file has to be chosen again:** Postglow remembers the names of files you send,
  not the files. Choose them again after a restart.

## Your data

Postglow keeps your requests, devices, variables and history in one file on your
computer. To back it up, close Postglow and copy the file. To start over, close
Postglow and delete it.

    Windows:  %AppData%\postglow\workspace.json
    Mac:      ~/Library/Application Support/postglow/workspace.json
    Linux:    ~/.config/postglow/workspace.json

The file isn't encrypted. It includes any passwords or tokens you put in a request.

## Mac and Linux

Unzip the download for your system, open a terminal in its folder and run
`./postglow`. If macOS blocks it, allow it under System Settings > Privacy &
Security. If macOS asks about devices on your local network, allow that too.

Without Edge, Chrome or Chromium, Postglow opens as a tab in your default browser.

## For developers

Postglow is written in Go and uses only the standard library. The interface is a
web page inside the program, styled after Qt's Fusion style.

    go build .            # build for this computer
    go test ./...         # run the tests
    ./build.sh            # build every download into dist/ (the installer needs NSIS)
    go run ./cmd/mockwled # run a simulated WLED light at 127.0.0.1:8088

Options:

    -port 7878    port for the interface on this computer
    -data FILE    file to use instead of the workspace.json above
    -no-browser   open no window, and keep running until stopped

# This page shows unordered to do list for Skruuvi

Contributions are welcome.

## To do
- Add support for distinguishing the different RuuviTag sensor
  - Devices could be distinguished with different images in the [SelectDevicePage](https://github.com/miikasda/harbour-skruuvi/blob/dba14a83ddb587d7657f8c754a72374bc1404d2a/qml/pages/SelectDevicePage.qml)
  - We can get information from the model in [listdevices.cpp](https://github.com/miikasda/harbour-skruuvi/blob/dba14a83ddb587d7657f8c754a72374bc1404d2a/src/listdevices.cpp#L66)
    - No we cant. The Charasteristic show model "Ruuvi B" for all device types.
    - Need to find other way for this. One could be to check what sensors we have and decide the model that way
- Get rid of Python dependency
  - use bluez directly with DBus interface
- Make listing of devices in [listdevices.cpp](https://github.com/miikasda/harbour-skruuvi/blob/dba14a83ddb587d7657f8c754a72374bc1404d2a/src/listdevices.cpp) more robust
  - Concurrent scans does not always trigger the [onInterFacesAdded](https://github.com/miikasda/harbour-skruuvi/blob/dba14a83ddb587d7657f8c754a72374bc1404d2a/src/listdevices.cpp#L66). If there is some time between the scans, it works right.
- Add support to update the RuuviTags firmware
- Add support for other architectures
  - Currently only aarch64 and armv7hl is supported. I need to get physical devices with other architectures to be able to support those.
- Add support to read the [advertisement](https://docs.ruuvi.com/communication/bluetooth-advertisements) messages of RuuviTags in background when app is running
  - This would allow to log the sensor readings more frequent while the app is running
  - Should probably be optional feature
  - When this is done, maybe add some alarm features for sensor readings too
- Add support for sending the data straight to external database
  - This should be optional feature
- Add "Fetch new data" option to Select device [ContextMenu](https://github.com/miikasda/harbour-skruuvi/blob/67202080821bdd88c01c057ffd61cc38d2c8337e/qml/pages/SelectDevicePage.qml#L178C16-L178C16)
  - This idea came from community member mdx
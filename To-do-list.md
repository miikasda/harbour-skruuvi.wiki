# This page shows unordered to do list for Skruuvi

Contributions are welcome.

## To do
- Add support for exporting the sensor readings as csv
- Add support for distinguishing the different RuuviTag sensor
  - Devices could be distinguished with different images in the [SelectDevicePage](https://github.com/miikasda/harbour-skruuvi/blob/dba14a83ddb587d7657f8c754a72374bc1404d2a/qml/pages/SelectDevicePage.qml)
  - We can get information from the model in [listdevices.cpp](https://github.com/miikasda/harbour-skruuvi/blob/dba14a83ddb587d7657f8c754a72374bc1404d2a/src/listdevices.cpp#L66)
- Get rid of Python dependency
  - use bluez directly with DBus interface
- Add notification to [SelectDevicePage](https://github.com/miikasda/harbour-skruuvi/blob/dba14a83ddb587d7657f8c754a72374bc1404d2a/qml/pages/SelectDevicePage.qml) if bluetooth is not turned on
- Make listing of devices in [listdevices.cpp](https://github.com/miikasda/harbour-skruuvi/blob/dba14a83ddb587d7657f8c754a72374bc1404d2a/src/listdevices.cpp) more robust
  - Concurrent scans does not always trigger the [onInterFacesAdded](https://github.com/miikasda/harbour-skruuvi/blob/dba14a83ddb587d7657f8c754a72374bc1404d2a/src/listdevices.cpp#L66). If there is some time between the scans, it works right.
- Add support for reading the battery voltage
- Add support for reading the movement counter
- Add support to update the RuuviTags firmware


## Finished


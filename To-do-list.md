# This page shows unordered to do list for Skruuvi

Contributions are welcome.

## To do
- Add support for exporting the sensor readings as csv
- Add support for distinguishing the different RuuviTag sensor
  - Devices could be distinguished with different images in the [SelectDevicePage](https://github.com/miikasda/harbour-skruuvi/blob/dba14a83ddb587d7657f8c754a72374bc1404d2a/qml/pages/SelectDevicePage.qml)
  - We can get information from the model in [listdevices.cpp](https://github.com/miikasda/harbour-skruuvi/blob/dba14a83ddb587d7657f8c754a72374bc1404d2a/src/listdevices.cpp#L66)
  - When doing this, do also the "Change the product images to transparent images" task
- Get rid of Python dependency
  - use bluez directly with DBus interface
- Add notification to [SelectDevicePage](https://github.com/miikasda/harbour-skruuvi/blob/dba14a83ddb587d7657f8c754a72374bc1404d2a/qml/pages/SelectDevicePage.qml) if bluetooth is not turned on
- Make listing of devices in [listdevices.cpp](https://github.com/miikasda/harbour-skruuvi/blob/dba14a83ddb587d7657f8c754a72374bc1404d2a/src/listdevices.cpp) more robust
  - Concurrent scans does not always trigger the [onInterFacesAdded](https://github.com/miikasda/harbour-skruuvi/blob/dba14a83ddb587d7657f8c754a72374bc1404d2a/src/listdevices.cpp#L66). If there is some time between the scans, it works right.
- Add support for reading the battery voltage
- Add support for reading the movement counter
- Add support to update the RuuviTags firmware
- Add support for other architectures
  - Currently only aarch64 and armv7hl is supported. I need to get physical devices with other architectures to be able to support those.
- Add about page to the application
  - Should be opened when the logo is clicked in the [SelectDevicePage](https://github.com/miikasda/harbour-skruuvi/blob/dba14a83ddb587d7657f8c754a72374bc1404d2a/qml/pages/SelectDevicePage.qml)
  - Use [Opal](https://github.com/Pretty-SFOS/opal) for this
- Add support to read the [advertisement](https://docs.ruuvi.com/communication/bluetooth-advertisements) messages of RuuviTags in background when app is running
  - This would allow to log the sensor readings more frequent while the app is running
  - Should probably be optional feature
- Add support for sending the data straight to external database
  - This should be optional feature
- Add "Fetch new data" option to Select device [ContextMenu](https://github.com/miikasda/harbour-skruuvi/blob/67202080821bdd88c01c057ffd61cc38d2c8337e/qml/pages/SelectDevicePage.qml#L178C16-L178C16)
  - This idea came from community member mdx
- Change the product images to transparent images
  - One can be found [here](https://ruuvi.com/i/u/ruuvi-tag-menu-v2.png)
  - When doing this, do also the "Add support for distinguishing the different RuuviTag sensor" task
  - This idea came from community member attah
- Change the [screenshot](https://github.com/miikasda/harbour-skruuvi/blob/11bc16a85433bb08fb1c22d1aa2519804d28013b/screenshots/select_device.png) showing the [selectDevicePage](https://github.com/miikasda/harbour-skruuvi/blob/11bc16a85433bb08fb1c22d1aa2519804d28013b/qml/pages/SelectDevicePage.qml) with open menu
  - This way users get hint that each device has menu options
  - This idea came from community member attah
- Improve the [plotting](https://github.com/miikasda/harbour-skruuvi/blob/11bc16a85433bb08fb1c22d1aa2519804d28013b/qml/pages/GraphData.qml) for long time periods
  - Change the name of the weekday to be dd.mm


## Finished

| Task                                                                                                                                                                  | Requested by | Commit                                                                                                 | Released in    |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------|--------------------------------------------------------------------------------------------------------|----------------|
| Add the missing pyotherside requirement to [spec](https://github.com/miikasda/harbour-skruuvi/blob/11bc16a85433bb08fb1c22d1aa2519804d28013b/rpm/harbour-skruuvi.spec) | Keto         | [1e637f9](https://github.com/miikasda/harbour-skruuvi/commit/1e637f9955c6f1abd7f2de699c658ecb6576251a) | To be released |
| Improve custom time interval plot logic                                                                                                                               | mdx          | [358cc48](https://github.com/miikasda/harbour-skruuvi/commit/358cc48aef4f40bfa6f8d86d3763f31a5c4b753d) | To be released |


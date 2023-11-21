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
- Add support for reading the battery voltage
- Add support for reading the movement counter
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


## Finished

| Task                                                                                                                 | Requested by | Commit                                                                                                                                                                                                         | Released in    |
|----------------------------------------------------------------------------------------------------------------------|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|
| Add the missing pyotherside requirement to spec                                                                      | Keto         | [1e637f9](https://github.com/miikasda/harbour-skruuvi/commit/1e637f9955c6f1abd7f2de699c658ecb6576251a)                                                                                                         | To be released |
| Improve custom time interval plot logic                                                                              | mdx          | [358cc48](https://github.com/miikasda/harbour-skruuvi/commit/358cc48aef4f40bfa6f8d86d3763f31a5c4b753d)                                                                                                         | To be released |
| Enhance x-axis labels for long time interval plots                                                                   |              | [d38ec5d](https://github.com/miikasda/harbour-skruuvi/commit/d38ec5d0430ef06f3e1dafe25ef2bf330a74b44e)                                                                                                         | To be released |
| Add about page                                                                                                       |              | [4f0f7ea](https://github.com/miikasda/harbour-skruuvi/commit/4f0f7ea344052b216775f7de39f2d8c047dbf32e)                                                                                                         | To be released |
| Change device list icon to transparent                                                                               | attah        | [7735b03](https://github.com/miikasda/harbour-skruuvi/commit/7735b03720fb9986362e616563cbdaa2d8b1eadb)                                                                                                         | To be released |
| Show devicemenu open in screenshot                                                                                   | attah        | [485c47d](https://github.com/miikasda/harbour-skruuvi/commit/485c47d028aa7240a09ae7b738889029b8b38b8f)                                                                                                         | To be released |
| Add support for fullscreen plots                                                                                     |              | [babefec](https://github.com/miikasda/harbour-skruuvi/commit/babefecb9c05c21e069df1c9c753cfb34427a7ac)                                                                                                         | To be released |
| Add notification if bluetooth is off to ListDevicesPage                                                              |              | [ddcc536](https://github.com/miikasda/harbour-skruuvi/commit/ddcc536961d3c74d3854373d1e91d4d3dd6c8483), [d7d0b80](https://github.com/miikasda/harbour-skruuvi/commit/d7d0b806fa7e60d8ce4d46e1fec39329d5b6bed0) | To be released |
| Add csv export functionality                                                                                         |              | [c51b2ea](https://github.com/miikasda/harbour-skruuvi/commit/c51b2ea5b0113d673feaeeb5b6cfb81735a59233)                                                                                                         | To be released |
| Do automatic building of packages and release with [github-sfos-build](https://github.com/CODeRUS/github-sfos-build) |              | [306cb10](https://github.com/miikasda/harbour-skruuvi/commit/306cb10a236186f9bb747f54c79eadd4bc90ffe6)                                                                                                         | In use         |

# appetizer-toolkit-py
Appetizer toolkit Python SDK is a python wrapper for using [appetizer-toolkit](https://github.com/appetizerio/appetizer-toolkit). `appetizer-toolkit` can run on Windows 7+, MacOS Mavericks+ and Linux x64. The Python SDK is also cross-platform.

## pre-requisite
- Download [appetizer-toolkit](https://github.com/appetizerio/appetizer-toolkit).
- Install adb from Android SDK; make sure `adb` is in your `PATH`.
- Enable ADB debugging on the device and connect your android devices via USB with your PC. Type `adb devices` to make sure devices are ready.

## Installation
```
pip install appetizer-toolkit-py
```

## Usage
All SDK methods are pydoc-ed. Make sure to refer to docstring for detailed description, parameters types, etc.
- initialize the `Appetizer` object to find `appetizer-toolkit`
  ```python
  from appetizer-toolkit-py import Appeitizer
  appetizer = Appetizer(toolkit='path/to/the/toolkit/executable`) # e.g. ./appetizer-toolkit/appetizer-linux-x64
  ```
This `Appetizer` is used for all appetizer services.

### Device Control
- list devices connected to the development machine
  ```python
  print (appetizer.devices.list())
  ```

- take screen shot
  ```python
  appetizer.devices.take_screenshot("path/to/save/jpg/file", "serial_number")
  ```

- install an APK file to mulitple devices
  ```python
  appetizer.devices.control(["serialno1", "serialno2"], 'install', 'path/to/APK/file')
  ```

- Device mirroring: synchronize the touchscreen input events from one device (master) to many (slaves), in real-time
  ```python
  appetizer.devices.mirror(master_device_serial_number, list_of_slave_deivces_serial_number)
  ```

### Trace Management

- record trace
  ```python
  appetizer.trace.record(path_to_save_file, device_serial_number)
  ```

- replay trace
  ```python
  appetizer.trace.replay(path_to_trace_file, list_of_devices_serial_number)
  ```

- get trace information
  ```python
  print(appetizer.trace.get_info(path_to_trace_file))
  ```

### ADB server control
- start adb server
  ```python
  appetizer.adb.start_server()
  ```

- stop adb server
  ```python
  appetizer.adb.kill_server()
  ```

- show adb server information
  ```python
  print(appetizer.adb.check_server())
  ```

- detect the path to adb binary in the Android SDK
  ```python
  print(appetizer.adb.detect_adb())
  ```

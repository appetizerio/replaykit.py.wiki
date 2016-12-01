# appetizer-toolkit-py
This SDK is a python wrapper of [appetizer-toolkit](https://github.com/appetizerio/appetizer-toolkit).

## Installation
	pip install appetizer-toolkit-py

## Pre-requirements
- Install [appetizer-toolkit](https://github.com/appetizerio/appetizer-toolkit).
- Install adb.
- Enable ADB settings on device and connect your android device using usb with your PC.

## Usage

### Device Control

- init
  ```python
  from appetizer-toolkit-py import DeviceCommands, Appeitizer
  appetizer = Appetizer()
  deivce_commands = DeviceCommands(appetizer)
  ```

- list current deivces
  ```python
  device_list = device_commands.list()
  print(device_list)
  ```

- take screen shot
  ```python
  device_commands.take_screenshot(path_to_save_file, serial_number_of_device)
  ```

- run shell commands(take install apk as an example)
  ```python
  device_commands.control(list_of_devices_serial_number, 'install', path_to_apk_file)
  ```

- Device mirroring(synchronize the touchscreen input events from one device (master) to many (slaves), in real-time)
  ```python
  device_commands.mirror(master_device_serial_number, list_of_slave_deivces_serial_number)
  ```

### Trace Management
- init
  ```python
  from appetizer-toolkit-py import DeviceCommands, Appeitizer
  appetizer = Appetizer()
  trace_commands = TraceCommands(appetizer)
  ```

- record trace
  ```python
  trace_commands.record(path_to_save_file, device_serial_number)
  ```

- replay trace
  ```python
  trace_commands.replay(path_to_trace_file, list_of_devices_serial_number)
  ```

- show trace information
  ```python
  print(trace_commands.get_info(path_to_trace_file))
  ```

### Run the plan

  ```python
from appetizer-toolkit-py import PlanCommands, Appeitizer
appetizer = Appetizer()
plan_commands = PlanCommands(appetizer)
plan_commands.run(path_to_plan_file, path_to_result_folder, list_of_devices_serial_number)
  ```



### ADB server control
- init
  ```python
  from appetizer-toolkit-py import ADBCommands, Appeitizer
  appetizer = Appetizer()
  adb_commands = ADBCommands(appetizer)
  ```

- start adb server
  ```python
  adb_commands.start_server()
  ```

- stop adb server
  ```python
  adb_commands.kill_server()
  ```

- show adb server information
  ```python
  print(adb_commands.check_server())
  ```

- detect the path to adb binary
  ```python
  print(adb_commands.detect_adb())
  ```

# Firmware installation

[Official guide](https://docs.pycom.io/updatefirmware/device/)

Follow official guide, and format the device, tested version: 1.20.2rc10




# PySense firmware Update
PySense firmware update, [guide link](https://docs.pycom.io/updatefirmware/expansionboard/),  [Mac bug fix](https://github.com/pycom/pycom-micropython-sigfox/issues/422)


# Pymesh installation
PyMesh firmware update(from pybytes), guide link
Possible error: Error reading the manifest, aborting: syntax error in JSON, to fix it, delete device from pybytes project and reinsert it
## Pymesh configuration
disable autostart -> quick way: delete `pybytes_config.json` -> Provisional method. deleting this file causes an error that prevents automatic startup. it is important to disable the automatic start as this causes the inability to customize the callback function and presents problems when it does not find a wifi network


# Software upload
Update Library to drive pysense [guide link](https://docs.pycom.io/datasheets/expansionboards/pysense2/)




# Server BLE Interface

## Class
```python
BleInterface(ble_name, message_cb)
```
`message_cb` is a callback function called when a message receive a notify

example:
```python
ble = bleConnection.BleInterface("FiPy_Ble", lambda mess: print("message form ble: ", mess))
```

now, whenever a message arrives from ble the function  will be called


## Method
message by Fyi from client device :
```python
BleInterface.write(text_message)
```
# Class
```python
PyMeshInterface(message_cb)
```
`message_cb` is a callback function that is called when a message is received by LoRa mesh

example:
```python
def from_data(rcv_ip, rcv_port, rcv_data):
    data = str(rcv_data, 'utf-8')
    print("Lora: ", data, " from ", rcv_ip)

    # user code to be inserted, to send packet to the designated Mesh-external interface
    for _ in range(3):
        pycom.rgbled(0x888888)
        time.sleep(.2)
        pycom.rgbled(0)
        time.sleep(.1)
    return


mesh = PyMeshInterface(from_data)
```

now, whenever a message arrives from the LoraMesh network the function from_data will be called


# Method 
```python
PyMeshInterface.send_brodcast_message(text_message)
```
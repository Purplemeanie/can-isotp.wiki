Welcome to the can-isotp wiki!

**_THIS PROJECT IS ABOUT GETTING CAN-ISOTP TO TALK TO A CATERHAM ECU. WE HAVE THEREFORE ADDED SUPPORT FOR TURNING OFF FLOW CONTROL. THIS HAS NOT BEEN EXTENSIVELY TESTED AND YOUR MILEAGE MAY VARY, i.e. OBSERVE EXTREME CAUTION IF USING THIS ON YOUR OWN CAR AND WE CANNOT PROVIDE ANY WARRANTIES REGARDING THIS PROJECT._**

Here's how to use it from python...

- Make sure can is loaded and can0 is up (sudo ip link set can0 up type can bitrate 500000)
- Make sure python-can-isotp is installed
- clone this project
- make
- sudo insmod net/can/can-isotp.ko

And here's some sample code:

`import isotp`

`s = isotp.socket()`

`#Configuring the sockets.`

`s.set_opts(0x480, frame_txtime=0) # 0x400 NOFLOW_MODE, 0x80 FORCESTMIN`

`s.bind("can0", isotp.Address(isotp.AddressingMode.Normal_29bits, rxid=0x0cbe0111, txid=0x0cbe1101))`

`#Serial Number Request`

`s.send(b'\x04\x00\x0d')`

`#RPM Request`

`print("Payload sent, waiting for end of transmission")`

`print(s.recv())`
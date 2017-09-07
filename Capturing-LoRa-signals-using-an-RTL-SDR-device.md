*Note: this tutorial is outdated*

This tutorial is intended for Software Defined Radio (SDR) beginners wishing to decode LoRa messages using gr-lora. We will be using a LoRa modem under our control in order to transmit messages, and an RTL-SDR to receive and display them back to the command line or Wireshark.

## Prerequisites

- gr-lora
- libosmocom
- GNU Radio Companion (GRC) software
- RTL-SDR device or any other SDR.
- LoRa modem for testing. The RN2483 LoRa chip is used in this tutorial.
- The [python-loranode RN2483 interface (optional)](https://github.com/rpp0/python-loranode)

## Setup

As the first step we will build the GRC flow graph. Create a new flowgraph by selecting File > New > WX GUI. Since we're using an RTL-SDR, use drag the "RTL-SDR Source" block from the block tree panel to the grid view. Create a variable "freq" and set it to 868e6. Now configure the RTL-SDR block to use "freq" as its "Ch0 frequency", and set the "samp_rate" variable to 1 Msps. Finally, connect a "WX GUI FFT Sink" block to the "RTL-SDR Source" block for now, and set "Baseband freq" to "freq". The flowgraph now looks like this:

![RTL-SDR setup](https://github.com/rpp0/gr-lora/blob/master/docs/wiki/tutorial01/sdrtut_step1.png)

You can verify whether the LoRa modem is working correctly by transmitting a message at 868.1 MHz. If you have an RN2483 connected via serial over USB, you can do the following:

```
$ python
>>> from loranode import RN2483Controller
>>> c = RN2483Controller("/dev/ttyUSB0")
>>> c.set_sf(7)  # Set spreading factor 7
>>> c.set_cr("4/8")  # Set 4/8 coding
>>> c.send_p2p("00FF00FF")
```

A peak should appear centered at 868.1 MHz in the FFT plot during the transmission.

## Configure gr-lora

Drag the "LoRa Receiver" block to the grid view. Configure it so that it matches the transmitter's configuration:
- Spreading factor: 7
- Sample rate: samp_rate
- Frequency: freq
- Offset: 868.1e6 - freq
- Detection threshold: 0.01

The detection threshold must be larger than the complex magnitude of noise. `0.01` should be fine in normal cases when the received signal is relatively strong. When capturing with an USRP, the signal strength is usually much lower and the threshold should reflect this.

The flowgraph now looks like this:

![gr-lora setup](https://github.com/rpp0/gr-lora/blob/master/docs/wiki/tutorial01/sdrtut_step2.png)

## Run the flowgraph

Finally, run the flowgraph and transmit a message with the LoRa device. 

```
>>> c.send_p2p("FFFFFFFF")
```

The output should be printed to the terminal as shown below

![Decoded LoRa message](https://github.com/rpp0/gr-lora/blob/master/docs/wiki/tutorial01/sdrtut_step3.png)

You can also use a "Message Wireshark Sink" block and connect it to the "frames" output port of the "LoRa Receiver" block to send the LoRa frame payload to a UDP socket. This way, the frame payloads can be inspected in Wireshark, or they can be processed further by another application.
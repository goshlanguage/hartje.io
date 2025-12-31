---
title: "OrangePi 5"
date: 2025-10-19T13:14:54-05:00
draft: false
---

The original Raspberry Pi released on February 29, 2012 <sup>[1]</sup>, at an astounding $35 USD. A low cost, credit card sized computer redefined what was possible for educational computation and ignited innovation in homebrew, homelab, and hacker communities worldwide. 

Since then, copycat clones have pushed the form factors smaller, enhanced hardware capabilities, and added new features with every generation. By 2025, it's possible to get a full blown ARM64 server with enterprise features for under $500 USD. For example, the [Radxa Rock5 ITX+](https://radxa.com/products/rock5/5itxp).

In my homelab, I run a fleet of over 30 RK3588 boards from the Pine RockPro64 to the Orangepi5. Managing Kubernetes and building a Ceph cluster on these boards has been full of challenges, but also full of learning. Among them, my favorite board is the Orange Pi5 (v1.2). Let’s dive in.  

## The Hardware

![OrangePi 5 Top Down](/images/2025/orangepi5-topdown.png)

## Debug

Debugging the Orangepi5 is made somewhat easy by it's seperate 3 pin UART pinout.

![orange pi 5 1.2 pinout](/images/opi5-pinout.png)

To properly utilize this, you will need a USB to UART that supports `1500000` baud connections. The CH340 chipset is popular for this. Here's a [datasheet](https://cdn.sparkfun.com/datasheets/Dev/Arduino/Other/CH340DS1.PDF) in case you want to build one from scratch. They are also readily available on Amazon/Alibaba (search CH340).

You will likely need to install the CH340 driver to utilize this. See [Sparkfun](https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/linux) for more information.

Once you wire it up, and plug it in, you can use screen to initiate a connection, eg:

```sh
screen /dev/ttyUSB0 1500000
```

> NOTE: Your device may use a different name

## RK3588 NPUs

The Orangepi5 comes with an NPU capable of 6 TOPS, or Tera Operations per Second. This can be consumed by either running a model that has been converted using the RKLLM-Toolkit, or by writing your own code. For this, `rknn` is a Rockchip specific nueral network implementation that can be found at [github.com/airockchip/rknn-toolkit2](https://github.com/airockchip/rknn-toolkit2/).

To install it, you may be able to get up and running with:

```sh
sudo apt-get update
sudo apt-get install cmake python3 python3-dev python3-pip libxslt1-dev zlib1g zlib1g-dev libglib2.0-0 libsm6 libgl1-mesa-glx libprotobuf-dev gcc

pip install rknn-toolkit2
```

For more detailed installation instructions, see [Radxa](https://docs.radxa.com/en/rock5/rock5b/app-development/rknn_install).

Once installed, you can begin to play around with the SDK:

```python
from rknn.api import RKNN
```

See also, [Luckfox](https://wiki.luckfox.com/Luckfox-Pico-Plus-Mini/RKNN/) has a good explanation of exporting other models, like YOLO5 for use on these NPUs.

## References

[1] [Raspberry Pi - Wikipedia](https://enwikipedia.org/wiki/Raspberry_Pi)
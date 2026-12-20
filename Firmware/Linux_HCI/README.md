# OpenHaystack HCI Script for Linux

This script enables Linux devices to send out Bluetooth Low Energy advertisements such that they can be found by [Apple's Find My network](https://developer.apple.com/find-my/).

## Disclaimer

Note that the script is just a proof-of-concept and currently only implements advertising a single static key. This means that **devices running this script are trackable** by other devices in proximity.

## Requirements

The script requires a Linux machine with a Bluetooth Low Energy radio chip, a Python environment, and `hcitool` installed. We tested it on a Raspberry Pi running the official Raspberry Pi OS.

## Usage

1. On your Mac, open OpenHaystack and select the accessory you want to advertise, or follow [Adding a new accessory](../../README.md#usage) to create one. Right-click the accessory and choose _Copy advertisement key_ → _Base64_. This copies the accessory's public advertisement key. Its private key stays on your Mac.
2. On your Linux device, run the following command from the directory containing `HCI.py`. Replace `<ADVERTISEMENT_KEY>` (including the angle brackets) with the Base64 value you copied:

   ```bash
   sudo python3 HCI.py --key <ADVERTISEMENT_KEY>
   ```

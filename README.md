# NeuronWireless_sonsei

## GLUPSK fork

Dygma's Sonsei firmware 1.2.0 (tag `Sonsei_v1.2.0`) with fixes for Autoshift, Superkeys and CapsWord, Unshift for keys set to carry Shift, shifted Autoshift keys, and LED features: key colors set live from the computer, a digital rain effect, and keys that toggle an LED effect or step the brightness.
The fixed firmware is on branch `sonsei-v1.2.0-glupsk`. Branch `main` is Dygma's code, unchanged.

<div align="center"><a href="sonsei.jpg"><img src="sonsei.jpg" alt="Dygma Sonsei on a Lenovo Yoga 14 inch" width="300"></a></div>

## GLUPSK changes

Only the key and LED logic on the "Neuron" main chip (nRF52840). Everything else is Dygma's 1.2.0 code.

- Autoshift, in [kaleidoscope_adapter, branch `fix-autoshift-rollover`](https://github.com/glupsk/kaleidoscope_adapter/tree/fix-autoshift-rollover):
  - A fast roll no longer types its first key twice: "mou" came out as "momu".
  - Keys held while Autoshift sends a letter are no longer typed twice.
  - A letter rolled after a Superkey's tap now gets its Autoshift: Space and then a long press of "i" typed " iiiii" instead of " I". This takes changes in Qukeys, which runs every Superkey with just a tap and a modifier or layer hold.
  - In a very fast roll after such a Superkey, two letters no longer swap places.
  - A capital let go at the same moment as another letter's tap is no longer typed again.
  - With Ctrl, Alt, Shift or Win held, an Autoshift key is sent at once, so shortcuts work whichever key comes up first. Ctrl+A typed a plain "a" when Ctrl came up first, and a long press sent Ctrl+Shift+A.
  - A letter rolled after any other Superkey's tap, such as one with an Enter hold, now gets its Autoshift too. This takes a small addition to the Superkey code, in Kaleidoscope-Dygma.
  - Still open: if a modifier and an Autoshift letter go down in the very same millisecond, the letter can come out without the modifier, for example "a" instead of Ctrl+A. Pressing the modifier even 1 ms earlier works. Likewise, a letter that goes down in the same millisecond as a Superkey comes up gets no Autoshift.
- Superkeys, in [Kaleidoscope-Dygma, branch `fix-superkeys`](https://github.com/glupsk/Kaleidoscope-Dygma/tree/fix-superkeys):
  - Keys rolled after a Superkey are typed once and in order. A Superkey's Space followed quickly by "(" typed "( (" instead of " (".
  - Keys are no longer typed twice when a Superkey fires with Shift held.
  - A quick second tap of a Superkey is no longer lost.
  - A Superkey with Shift on its tap stays Shift while it is held, when a letter interrupts it before the hold time. Shift and a quick "abc" typed "abc" instead of "ABC": the Superkey sent an empty action right after the Shift and let it go. This hit Superkeys with more than a tap and a hold set; the others run as qukeys. Any other modifier on the tap stays held the same way, while a character tap such as Space is still typed once.
- CapsWord, in [kaleidoscope_adapter, branch `sonsei-v1.2.0-glupsk`](https://github.com/glupsk/kaleidoscope_adapter/tree/sonsei-v1.2.0-glupsk):
  - CapsWord now works from a Superkey. On a Superkey's tap or double tap, it never switched on ([Dygmalab/Bazecor#1163](https://github.com/Dygmalab/Bazecor/issues/1163)). A Superkey with Shift on hold and CapsWord on double tap now does both.
- Unshift, a new plugin in [kaleidoscope_adapter, branch `sonsei-v1.2.0-glupsk`](https://github.com/glupsk/kaleidoscope_adapter/tree/sonsei-v1.2.0-glupsk):
  - A key set to carry Shift, such as Shift+1 for "!", types its unshifted character while Shift is held: Shift and "!" type "1". This applies to every such key on every layer, but not to Shift that Autoshift or CapsWord adds.
  - A key pressed after it, while Shift is still held, gets Shift again.
  - Still open: if Shift and the key go down in the very same millisecond, the key can still come out shifted.
- Shifted Autoshift keys, in [kaleidoscope_adapter, branch `sonsei-v1.2.0-glupsk`](https://github.com/glupsk/kaleidoscope_adapter/tree/sonsei-v1.2.0-glupsk):
  - An Autoshift key with Shift the other way round: a tap types the shifted character and a long press the unshifted one, for example "!" and "1". With Shift held it types the unshifted one.
  - Bazecor has no picker for it. In the Layout Editor, choose "Custom Keycode" and enter `D02D` plus the key's HID code, in hex: `D04B` for "!" and "1". It works for the same keys as Autoshift: letters, digits and punctuation.

## GLUPSK LED changes

In [NeuronLedLibrary, branch `sonsei-v1.2.0-glupsk`](https://github.com/glupsk/NeuronLedLibrary/tree/sonsei-v1.2.0-glupsk), [kaleidoscope_adapter, branch `sonsei-v1.2.0-glupsk`](https://github.com/glupsk/kaleidoscope_adapter/tree/sonsei-v1.2.0-glupsk) and [NeuronWirelessLibs, branch `sonsei-v1.2.0-glupsk`](https://github.com/glupsk/NeuronWirelessLibs/tree/sonsei-v1.2.0-glupsk). None of it writes to the keyboard's flash: a restart brings back the saved colors and brightness.

- Live LEDs: `led.live.*` Focus commands, the protocol Bazecor uses, set the palette, the key colors and the backlight brightness in RAM from a program on the computer. The comment that starts with `led.live.palette` in LEDManager.cpp lists the commands and when live mode ends.
- Rain, a new LED effect: "Matrix" digital rain down the key columns, drawn by the Neuron. Typing makes it fall faster, and a key pressed in the four rows above the thumb keys starts a drop at the top of its column. `led.rain.*` commands change its colors, speed, density, trail and more, in RAM; the comment that starts with `led.rain.color` in LEDEffect-Rain.cpp lists them. It is the last effect the LED effect key steps to.
- Toggle-effect keys: switch to an LED effect, and back to the one before on the next press. In the Layout Editor, choose "Custom Keycode" and enter `4310` plus the effect's number, in hex: `4310` for the layer colors, `4311` for Rainbow, `4319` for the rain.
- LED brightness keys: step the backlight brightness down or up, about 26% a step, whatever effect shows. Custom keycodes `4320` and `4321`. The brightness they set lasts until the connection to the computer drops.
- The Neuron sends up to 4 packets per message to the keyscanner, instead of 1.

On this branch, `libraries` points at the glupsk NeuronWirelessLibs fork, whose `kaleidoscope_adapter` and `NeuronLedLibrary` point at the glupsk forks, which bring in all of the changes above. All other sub-repos are Dygma's, at the commits Sonsei 1.2.0 uses.

## GLUPSK clone

Clone this branch with all its sub-repos. Dygma lists most sub-repos with SSH addresses. The `-c` setting fetches them over HTTPS instead, so no GitHub key is needed.

```bash
git -c "url.https://github.com/.insteadOf=git@github.com:" clone --recurse-submodules -b sonsei-v1.2.0-glupsk https://github.com/glupsk/NeuronWireless_sonsei.git
```

## GLUPSK build

Tested on Ubuntu 26.04 in WSL.

1. Install make, bzip2, and Python 3 with numpy and IntelHex:

   ```bash
   sudo apt install make bzip2 python-is-python3 python3-numpy python3-intelhex
   ```

2. Get Arm's GCC 10.3, the version Dygma builds with. Newer GCC versions are not tested.
   Its MD5 is `2383e4eb4ea23f248d33adc70dc3227e`.

   ```bash
   curl -L -O https://developer.arm.com/-/media/Files/downloads/gnu-rm/10.3-2021.10/gcc-arm-none-eabi-10.3-2021.10-x86_64-linux.tar.bz2
   tar -xjf gcc-arm-none-eabi-10.3-2021.10-x86_64-linux.tar.bz2
   export ARM_GCC="$PWD/gcc-arm-none-eabi-10.3-2021.10/bin"
   ```

3. Get Nordic's nRF5 SDK 17.1.0 and unpack it into `libraries/SDK`. It isn't in any repo.
   Its MD5 is `024efaa45cf2294a60f6308caba28e6e`.

   ```bash
   curl -L -O https://nsscprodmedia.blob.core.windows.net/prod/software-and-other-downloads/sdks/nrf5/binaries/nrf5_sdk_17.1.0_ddde560.zip
   python3 -m zipfile -e nrf5_sdk_17.1.0_ddde560.zip NeuronWireless_sonsei/libraries/SDK/
   ```

4. Build:

   ```bash
   cd NeuronWireless_sonsei/build
   rm -rf release
   PATH="$ARM_GCC:$PATH" make release SONSEI_NEURON_FW_VERSION=v1.2.0 SONSEI_FW_VERSION=v1.2.0+glupsk2
   ```

   The result is `release/NeuronWireless_sonsei_sealed.bin`. The build is reproducible, so its SHA-256 should be `5e9adcb6e8381bda8c0217368e4499803017fb6b07769d207dc26061aa78ebe6`.

   `v1.2.0+glupsk2` is the version Bazecor shows. Bazecor ignores the part after `+`, so it treats this as 1.2.0 and doesn't offer to replace it with Dygma's 1.2.0.

## GLUPSK install with Bazecor

You do this at your own risk. I have found no Dygma documentation regarding how to force a Sonsei into bootloader mode, so a firmware that doesn't start may be hard to recover.

These steps are from installing this build with Bazecor 1.13.0 on Windows.

1. Make a folder holding the two files:
   - `Wireless_neuron.bin` from renaming our build file.
   - `keyscanner.bin` from Dygma's [Sonsei 1.2.0 release](https://github.com/Dygmalab/Firmware-release/releases/tag/Sonsei_v1.2.0).
1. Set the keyboard switch to USB and plug in the keyboard to a USB port directly on the computer.
2. Open Bazecor.
3. Under "Keyboard Manager" connect to the keyboard.
4. Under "Firmware Update" and "Update to the version", click the chip icon with tooltip "Install a custom firmware".
5. Click "Select folder" and choose the folder containing the two bin files from step 1. Both files get a check mark and "Ready for installation".
6. Click "Add custom firmware". The version box now says "Custom firmware".
7. Click "Reflash".
8. Click "Let's start".
9. Beyond this is the point of no return. Follow the on-screen instruction "Tap the Top Left Key". Bazecor flashes the keyscanner and then the Neuron.
10. Click "Restore last backup".
11. Right away, before switching keyboard to BT, remove the bluetooth pairing on every device it was paired with. Only when pairings are gone from all devices, set the switch to BT and pair it again. If any device still has the old pairing while BT is switched on and pairing, the keyboard can end up in some kind of "undefined" state.
    - Trivia: This accidentally happened to me when I updated to the latest firmware soon after receiving the keyboard. One of my computers tried to connect over BT while my keyboard was in BT pairing and caused the keyboard to go dark and unresponsive. After switching between USB/OFF/BT a few times in shear panic! I eventually saw the keyboard appear in Bazecor. All key and light settings were zeroed out (probably part reason the keyb appeared unresponsive) so I did a successful factory reset. I haven't looked into the issue further, so I can't provide further detail regarding exactly what caused it or which of the things I tried finally solved it. 

To go back to Dygma's firmware, install the two files from Dygma's release the same way.

---

DYGMA'S ORIGINAL README FOLLOWS.

---

# NeuronWireless_sonsei
nRF MCU family version for the Neuron Platform

## Cloning the Repository with Submodules
To get a full copy of the repository, including all submodules:

1. Clone the repository:

```bash
git clone git@github.com:Dygmalab/NRF-Neuron.git
```

2. Navigate to the cloned directory and update the submodules:

```bash
cd NRF-Neuron && git submodule update --init --recursive
```

## Target device
NeuronWireless_sonsei is built to be loaded into the Nordic Semiconductor nRF52833 microcontroller.

## FLASH Memory Architecture

|                       |                           |
|-----------------------|---------------------------|
| NeuronWireless_sonsei   | 0x00027000 - ...          |
|-----------------------|---------------------------|
| Softdevice S140       | 0x00001000 - 0x00026FFF   |
| MBR                   | 0x00000000 - 0x00000FFF   |

## Requirements
* `make 4.3`
* `gcc-arm-none-eabi 10.3`
* `python 3.11`
* `IntelHex` Python library

## NRF-Neuron Project Setup Guide on Ubuntu

To cover these requirements in Ubuntu based distributions, install the `build-essential` package. For other Linux distros install them independently.

Install the toolchain for the arm chips

```sudo apt install gcc-arm-none-eabi```

For installing the `IntelHex` call

```sudo pip install intelhex```

## Get NRF SDK

* Download the Nordic Semiconductor SDK [nrf5_sdk_17.1.0_ddde560](https://nsscprodmedia.blob.core.windows.net/prod/software-and-other-downloads/sdks/nrf5/binaries/nrf5_sdk_17.1.0_ddde560.zip)
* Unpack the `nrf5_sdk_17.1.0_ddde560` into the `libraries/SDK/nRF5_SDK_17.1.0_ddde560` folder

## Build

`cd NeuronWireless_sonsei/build`

`make release` or `make debug`

## Flash

In order to upload the firmware into the Neuron, download Dygma Bazecor

https://github.com/Dygmalab/Bazecor/releases/latest

On Bazecor "Firmware Update" page, choose your proprietary firmware.

## NRF-Neuron Project Setup Guide on Windows 10

## Setting up the Compilation Environment

1. Download the `gcc-arm-none-eabi-10.3-2021.10-win32.exe` package from the following link: [ARM Developer Downloads](https://developer.arm.com/downloads/-/gnu-rm).

2. Install the downloaded package in `C:\gcc-arm`.

3. Add the `C:\gcc-arm\bin` directory to your system's PATH.

4. Download and install MSYS2 from this link: [MSYS2](https://www.msys2.org/).

5. MSYS2 comes with five different terminals. Open the `MSYS2 MINGW64` terminal and run the following command to update the packages:

```bash
pacman -Syu
```

6. Next, execute the following command to install `make`:

```bash
pacman -S make
```

7. Add the `arm-none-eabi-gcc` compiler to the MSYS2 PATH. Go to `C:\msys64\home\<YourUserName>` and add the following line to the `.bashrc` file: 

```bash
export PATH=$PATH:/c/gcc-arm/bin
```

8. Close and reopen the terminal. Check that the compiler has been added successfully by running:

```bash
arm-none-eabi-gcc --version
arm-none-eabi-g++ --version
```

## Get NRF SDK

* Download the Nordic Semiconductor SDK [nrf5_sdk_17.1.0_ddde560](https://nsscprodmedia.blob.core.windows.net/prod/software-and-other-downloads/sdks/nrf5/binaries/nrf5_sdk_17.1.0_ddde560.zip)
* Unpack the `nrf5_sdk_17.1.0_ddde560` into the `libraries/SDK/nRF5_SDK_17.1.0_ddde560` folder

## Setting up the Flashing Tool

1. Download and install 'nRF Connect for Desktop' from this link: [nRF Connect for Desktop](https://www.nordicsemi.com/Products/Development-tools/nrf-connect-for-desktop).

2. Open 'nRF Connect for Desktop' and install the ‘Programmer’ app to flash the project onto the microcontroller.

With these steps, you should have successfully set up your development and flashing environment for the NRF-Neuron project.

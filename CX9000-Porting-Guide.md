# Introduction

This repository aims to maintain Synaptics I2S audio device drivers to the different kernel version. We created new branches based on old kernel version branches for storing backport I2S audio driver and also other components that are required.

Furthermore, the codec driver is cross-version/platform. Not all kernel versions are tested. But if you can't find the your kernel version in backport branches, you still can use the code from ANY backport branch. The supported kernel version is  `4.4` currently, and we have tested it working on `4.4` and `4.9` version already. 

**This tree contains many more SoC CPU and CODEC drivers than the mainline Linux kernel and is used for the development of new ASoC features and drivers.**

- [Introduction](#introduction)
  * [Backport Branches](#backport-branches)
  * [Tested Kernel Versions](#tested-kernel-versions)
- [CX9000 I2S Codec](#cx9000-i2s-codec)
  * [CX9000 High Power Stereo ClassD Amplifier](#cx9000-high-power-stereo-classd-amplifier)
  * [CX9000 Block Diagram](#cx9000-block-diagram)
  * [CX9000 Features](#cx9000-features)
  * [CX9000 Driver](#cx9000-driver)
    + [Source Files](#source-files)
    + [Adding CX9000 Codec Module to Linux Kernel](#adding-cx9000-codec-module-to-linux-kernel)
    + [Instantiate the Codec Device](#instantiate-the-codec-device)
      - [a. Using Device Tree](#a-using-device-tree)
      - [b. Using Board File](#b-using-board-file)
    + [Adding ASoC Machine Driver](#adding-asoc-machine-driver)
      - [Using ASoC simple-card-plus driver](#using-asoc-simple-card-plus-driver)
      - [Adding the CX9000 codec driver into SoC Kconfig file](#adding-the-cx9000-codec-driver-into-soc-kconfig-file)
  * [Testing](#testing)
  * [Troubleshooting](#troubleshooting)
  * [References](#references)

## Backport Branches

Backport branch names are in the format `SSS-vN.W.y`, where `SSS` are three-letter acronym of SoC board name. e.g.  `bbb` is "Beagle Bone Black", `N.W` are the base Linux kernel version for this branch.


| backport branch | The base of kernel branch |  SoC board name  | CX9000 driver |
| :-------------: | :-----------------------: | :--------------: | :-----------: |
|  `rpi-v4.4.y`   |          v4.4.y           | Raspberry Pi 2/3 |   Available   |
|  `rpi-v4.9.y`   |          v4.9.y           | Raspberry Pi 2/3 |      TBD      |


## Tested Kernel Versions
The followings are kernel versions we have tested.

| Kernel Version | CX9000 driver |
| :------------: | :-----------: |
|     `4.4`      |    Tested     |
|     `4.9`      |    Tested     |




# CX9000 I2S Codec
This is porting guide of - How to enable Synaptics CX9000 Audio Codec on Linux platform.

## CX9000 High Power Stereo ClassD Amplifier

The Synaptics CX9000 is a high performance, high efficiency AudioSmart™ Class-D stereo audio amplifier with integrated advanced speaker protection and programmable EQ/DRC. The amplifier can deliver 8.36W per channel into 8-ohms loads and 15.5W per channel into 4-ohms loads, all at 1% THD+n.

A programmable second order High Pass Filter, and 14-band hardware EQ can be used to create an optimal frequency response for the speakers while the multi-band Dynamic Range Compressor (DRC) enables high-quality, high output level audio on integrated speakers without clipping or distortion.

The post-processed hardware echo reference ensures maximum AEC performance for all applications including Skype for Business Certification.

An I2C host control interface is provided as well as a streaming interface that supports multiple formats for host audio streaming, including I2S (Left/Right-Justified), DSP, PCM, and TDM. Multiple GPIO's are available along with a host interrupt.




## CX9000 Block Diagram
Below is the block diagram of CX9000 I2S Audio Codec.

Note that this block diagram doesn’t contain all components, but only components is used by driver.
![CX9000 Diagram](https://github.com/AimarLiu123/imgs/blob/master/cx9000_diagram.png)



## CX9000 Features

CX9000 is a stand-alone "Smart Amplifier", with the following features:

- High-Powered Class-D speaker amplifier

- Smart Amp 2 ("SA2") speaker protection

- 7-band EQ

- 3-band DRC

- 2nd order high-pass filter (for DC blocking)

- Support for 44.1, 48, 96 and 192Ksps

  - Support for 44.1Ksps requires PLL adjustment

- I2C host control interface

- I2S/TDM host audio data interface

  - Stereo speaker stream (from host)
  - Stereo AEC reference stream (to host)
  - Stereo I and V measurement streams for SA2 (to host)

- Fault IRQ output (open-drain)

  ​


## CX9000 Driver

This section gives a step by step guide for porting CX9000 audio codec to Linux kernel `4.4`. but the concepts can be applied to any kernel after kernel `4.1`

This section describes the procedure to compile and integrate all the required software components

### Source Files ###

The files associated with this codec are:

- [sound/soc/codecs/cx9000.c](https://github.com/conexant/codec_drivers/blob/rpi-4.4.y/sound/soc/codecs/cx9000.c)

- [sound/soc/codecs/cx9000.h](https://github.com/conexant/codec_drivers/blob/rpi-4.4.y/sound/soc/codecs/cx9000.h)

- [Documentation/devicetree/bindings/sound/cnxt,cx9000.txt](https://github.com/conexant/codec_drivers/blob/rpi-4.4.y/Documentation/devicetree/bindings/sound/cnxt%2Ccx9000.txt)

### Adding CX9000 Codec Module to Linux Kernel ###
1. **Put driver files at <kernel>/sound/soc/codecs**

2. **Open & edit <kernel>/sound/soc/codecs/Makefile**

3. **Add driver files to get compiled**

```
snd-soc-cx9000-objs := cx9000.o

obj-$(CONFIG_SND_SOC_CX9000)   += snd-soc-cx9000.o
```

4. **Open & edit <kernel>/sound/soc/codecs/Kconfig**

5. **Add new driver options**

```
config SND_SOC_CX9000
	tristate "Synaptics CX9000 AMPLIFIER"
 	depends on I2C
```
6. **Also add the following statement within "config SND_SOC_ALL_CODECS"**

```
select SND_SOC_CX9000 if I2C
```


### Instantiate the Codec Device ###
Unlike PCI or USB devices. The audio codec is a platform device which is not enumerated at hardware level. Instead, software must know which device are connected on each I2C bus, and what address are using. There are two approaches to have OS knows where I2S codec is.

- a. Using Device Tree  (Strongly recommend)
- b. Using Board File

#### a. Using Device Tree ####
You can find the codec binding document at:
<kernel>/Documentation/devicetree/bindings/sound/cnxt,cx9000.txt.

Example:
```
codec_i2c: cx9000@33 {
	/* necessary */
	compatible = "cnxt,cx9000";
	reg = <0x33>;
	pinctrl-names = "default";
	pinctrl-0 = <&enable_pins>;
	enable-gpios = <&gpio 23 0>;
	status = "okay";
};
```

Adding above into your device tree according to your board dts file.

For Rpi, it should be at <kernel>/arch/arm/boot/dts/overlays/rpi-xxx.dts

#### b. Using Board File ####

If kernel version doesn't support Device Tree, then you need to initiate the I2S codec device through board file. The location of board file should be at <kernel>/arch/arm/mach-xxx/, where `xxx` is the name of SoC.
Please use the following information to Instantiate the I2S codec device.

| Type        | Value    |
| ----------- | -------- |
| I2C Address | `0x33h`  |
| I2C ID      | `cx9000` |

### Adding ASoC Machine Driver  ###
The main purpose of machine driver is to glue ASoC platform and ASoC codec driver together. The location of the machine driver files should be at <kernel>/sound/soc/<SoC Name>

e.g. For Raspberry Pi 2/3 - it is at <kernel>/sound/soc/bcm/

Basically, we suggested that you can utilize the existing machine driver or you can develop entirely new machine driver instead. Furthermore, for the latest of kernel version (kernel 4.1 later) which provides the generic ASoC machine driver - `simple card` driver which allow you to configure the machine configuration via device tree without any code change needed.

But `simple card` driver is not able to customize specific configuration(ex: frame size) via device tree, so we create `simple card plus` driver  to make it more flexible on different platform.

The following are the steps to add `simple card plus` (based on simple card driver of Linux kernel 4.4 ) driver into kernel:

**Note:** simple card plus or simple card driver is based on Device Tree configurations. If your Linux kernel version doesn't support Device Tree, please utilize the existing machine driver or develop entirely new machine driver instead.

#### Using ASoC simple-card-plus driver

The files associated with simple-card-plus driver are:

- [sound/soc/generic/simple-card-plus.c](https://github.com/conexant/codec_drivers/blob/rpi-4.4.y/sound/soc/generic/simple-card-plus.c)

- [sound/soc/generic/simple-card-plus.h](https://github.com/conexant/codec_drivers/blob/rpi-4.4.y/sound/soc/generic/simple_card_plus.h)

Put `simple-card-plus` driver code at

```
<kernel>/sound/soc/generic/simple-card-plus.c
<kernel>/sound/soc/generic/simple-card-plus.h
```

Add source files to Makefile

```
snd-soc-simple-card-plus-objs   := simple-card-plus.o

obj-$(CONFIG_SND_SIMPLE_CARD_PLUS)          += snd-soc-simple-card-plus.o

```

Add new option into Kconfig

```
config SND_SIMPLE_CARD_PLUS
        tristate "ASoC Simple sound card plus support"
        help
          This option enables generic simple sound card plus support
```

Enable `simple-card-plus` sound card module via "make menuconfig"

![menuconfig](https://github.com/AimarLiu123/imgs/blob/master/menuconfig.png)

Or add the following line into the default configuration file (e.g. bcm2709_defconfig )

```
CONFIG_SND_SIMPLE_CARD_PLUS=m
```

Then add the following few line into device tree for the `simple-card-plus` configuration.

Example:

```
sound0: sound0@0 {
    compatible = "simple-audio-card-plus";
	pinctrl-names = "default", "mute";
	pinctrl-0 = <&irq_pins>;
	pinctrl-1 = <&mute_en_pins>;
	irq-gpios = <&gpio 17 0>;
	mute_en-gpios = <&gpio 26 0>;
	simple-audio-card,name = "smartspk-cx9000";
	simple-audio-card,mute-det-gpio = <&gpio 16 0>;
	status = "okay";
	/* I2S1 - cx9000-DSP */
	simple-audio-card,dai-link@0 {
		format = "i2s";
		bitclock-master = <&dailink0_master>;
		frame-master = <&dailink0_master>;
		bclk-ratio = <64>;
		dailink0_master: cpu {
			sound-dai = <&i2s>;
		};
		codec {
			sound-dai = <&cx9000>;
		};
		plat {
			sound-dai = <&i2s>;
		};
	};
};

	   fragment@3 {
                target = <&gpio>;
                __overlay__ {
                        irq_pins: irq_pins {
                                brcm,pins = <17>; /* pin-11 */
                                brcm,function = <0>; /* in */
                                brcm,pull = <2>; /* upe */
                        };
                };
        };

        fragment@4 {
                target = <&gpio>;
                __overlay__ {
                        enable_pins: enable_pins {
                                brcm,pins = <23>; /* pin-16 */
                                brcm,function = <1>; /* out */
                                brcm,pull = <1>; /* pu_down */
                        };
                };
        };

        fragment@5 {
                target = <&gpio>;
                __overlay__ {
                        mute_pins: mute_pins {
                                brcm,pins = <16>; /* pin-36 */
                                brcm,function = <0>; /* in */
                                brcm,pull = <1>; /* pu_down */
                        };
                };
        };

        fragment@6 {
                target = <&gpio>;
                __overlay__ {
                        mute_en_pins: mute_en_pins {
                                brcm,pins = <26>; /* pin-37 */
                                brcm,function = <1>; /* out */
                                brcm,pull = <1>; /* pu_down */
                        };
                };
        };
```



#### Adding the CX9000 codec driver into SoC Kconfig file

Add the follows in Kconfig file of your board.

e.g. For Raspberry Pi 2/3 - it is at <kernel>/sound/soc/bcm/Kconfig

```
config SND_BCM2708_SOC_CX9000_I2S
	tristate "Support for CX9000 EVK (I2S)"
	depends on SND_BCM2708_SOC_I2S || SND_BCM2835_SOC_I2S
	select SND_SOC_CX9000
	help
	  Say Y or M if you want to add support for Synaptics Smart Speaker to
          the CX9000 I2S interface.
```

Finally, enable it with adding the following configuration in board defconfig file.

 e.g. For Raspberry Pi 2/3 - it is put at <kernel>/arch/arm/configs/bcm2709_defconfig

```
CONFIG_SND_BCM2708_SOC_CX9000_I2S=m
```
## Testing

If driver is porting properly, you can see the card info with using the command:

```
root@raspberrypi:~ aplay -l
```

You will see the info as follows, where `smartspkXXXXX`is the card name.

```
**** List of PLAYBACK Hardware Devices ****
card 0: smartspkxxxx [smartspkxxxx], deivce 0: xxxxx
....
```

Also can play any wave file with using the command.

```
root@raspberrypi:~# aplay -Dhw:0 test.wav
```
Above '0' means the card number that we got from  "aplay -l"



Also can use alsamixer to control soundcard driver

```
alsamixer -c 0                            ## 0: means sound card number
```


![alsamixer](https://github.com/AimarLiu123/imgs/blob/master/alsamixer.png)



## Troubleshooting

TBD



## References
[ALSA SoC project] (https://www.alsa-project.org/main/index.php/ASoC)

[ASoC Kerenl documentation] (https://www.kernel.org/doc/html/v4.10/sound/soc/overview.html)

[ASoC: Supporting Audio on an Embedded Board] (http://events.linuxfoundation.org/sites/events/files/slides/belloni-alsa-asoc_0.pdf)

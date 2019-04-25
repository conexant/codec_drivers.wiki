# Introduction

This repository is used to maintain Synaptics I2S audio device drivers with legacy kernel versions. New kernel version branches, based on legacy kernel version branches, were also created for storing backport I2S audio drivers and other required components.

Additionally, the codec driver is a cross-version/platform and not all kernel versions are tested. However, if you cannot locate your kernel version in the backport branches, you still can use the codec code driver from ANY backport branch. The supported kernel version is currently `3.10`.

**This tree contains many more SoC CPU and CODEC drivers than the mainline Linux kernel and is used for the development of new ASoC features and drivers.**

- [Introduction](#introduction)
  * [Backport Branches](#backport-branches)
  * [Tested Kernel Versions](#tested-kernel-versions)
- [CX2X72X I2S Codec](#CX2X72X-i2s-codec)
  * [Overview](#overview)
  * [CX2X72X Block Diagram](#CX2X72X-block-diagram)
  * [CX2X72X Features](#CX2X72X-features)
  * [CX2X72X Driver](#CX2X72X-driver)
    + [Source Files](#source-files)
    + [Adding Codec Driver Module to Linux Kernel](#adding-codec-driver-module-to-linux-kernel)
    + [Instantiate the Codec Device](#instantiate-the-codec-device)
      - [a. Using Device Tree](#a-using-device-tree)
      - [b. Using Board File](#b-using-board-file)
    + [Adding ASoC Machine Driver](#adding-asoc-machine-driver)
      - [a. Using ASoC simple-card driver](#a-using-asoc-simple-card-driver)
      - [b. Using existing machine driver on your board](#b-using-existing-machine-driver-on-your-board)
  * [Testing](#testing)
  * [Amixer commands](#amixer-commands)
  * [Troubleshooting](#troubleshooting)
  * [References](#references)

## Backport Branches

Backport branch names use the convention  `SSS-vN.W.y`, where `SSS` is a three-letter acronym of the SoC board name. e.g.  `bbb` is "Beagle Bone Black", and `N.W` are the base Linux kernel versions for this branch.



| backport branch | The base of kernel branch |  SoC board name   |     CX2X72X driver      |
| :-------------: | :-----------------------: | :---------------: | :---------------------: |
|  `bbb-v3.14.y`  |          v3.14.y          | Beagle Bone Black |        Available        |
|  `rpi-v4.4.y`   |          v4.4.y           | Raspberry Pi 2/3  |        Available        |
|  `bbb-v4.4.y`   |          v4.4.y           | Beagle Bone Black |        Available        |
|  `rpi-v4.9.y`   |          v4.9.y           | Raspberry Pi 2/3  | Available in the future |


## Tested Kernel Versions
The following shows the kernel versions that have been tested.

| Kernel Version | CX2X72X driver |
| :------------: | :------------: |
|     `3.10`     |     Tested     |
|     `3.14`     |     Tested     |
|     `4.1`      |     Tested     |
|     `4.4`      |     Tested     |
|     `4.9`      |     Tested     |
|     `4.10`     |     Tested     |
|     `4.11`     |     Tested     |
|     `4.18`     |     Tested     |

# CX20721, CX22721, CX20723 I2S Codec
This is the porting guide for - How to enable Synaptics CX2X72X Audio Codec on Linux platform.

## Overview

CX2X72X devices are ultra-low power HiFi codecs that use a 2-watt Class-D amplifier. The devices feature a fully programmable parametric EQ and DRC and can be used in playback mode for achieving a richer sound quality. CX2X72X devices provide an I2S interface and can be used to transmit and receive audio data. An I2C interface can be used to control the device.


## CX2X72X Block Diagram
The following block diagram shows the CX2X72X I2S Audio Codec.

**Note:** This block diagram does not include all components, but only the components that are used by the driver.

![cx2072x_diagram](https://user-images.githubusercontent.com/25654620/52041796-6b6a2d80-2576-11e9-8bab-710bcb3665e8.png)

## CX2X72X Features

- Jack sense with headset/headphone detection

- Stereo headphone output (Port A)

- 2W Class-D speaker output with SpeakerShield (Port G)

- Stereo analog line output (Port E)

- Stereo analog line/mic in input (Port B)

- Stereo digital Mic input (Port C)

- Headset Mic input (Port D)

- Auto power saving

- Speaker DSP (DRC/EQ)

- Supported sample rate: 48 kHz

- Supported loopback feature for Acoustic Echo Cancellation (AEC) applications

## CX2X72X Driver

This section provides a step-by-step guide for porting a CX2X72X audio codec to Linux kernel `4.4`. The concepts can be applied to any kernel from kernel `3.10` forward.

This section describes the procedure to compile and integrate all the required software components.

### Source Files ###

The files associated with this device are:

- [sound/soc/codecs/CX2072X.c](https://github.com/conexant/codec_drivers/blob/rpi-4.4.y/sound/soc/codecs/cx2072x.c)

- [sound/soc/codecs/CX2072X.h](https://github.com/conexant/codec_drivers/blob/rpi-4.4.y/sound/soc/codecs/cx2072x.h)

- [Documentation/devicetree/bindings/sound/CX2072X.txt](https://github.com/conexant/codec_drivers/blob/rpi-4.4.y/Documentation/devicetree/bindings/sound/cx2072x.txt)

### Adding Codec Driver Module to Linux Kernel ###
1. **Place driver files 'CX2072X.c' and 'CX2072X.h' at <kernel>/sound/soc/codecs**

2. **Open and edit <kernel>/sound/soc/codecs/Makefile**

3. **Add the following statement into Makefile:**

```c
snd-soc-CX2072X-objs := CX2072X.o

obj-$(CONFIG_SND_SOC_CX2072X)   += snd-soc-CX2072X.o
```

4. **Open and edit <kernel>/sound/soc/Kconfig**

5. **Add new driver options**

```c
config SND_SOC_CX2072X
	tristate "Synaptics CX2072X CODEC"
 	depends on I2C
```
6. **Add the following declaration within SND_SOC_ALL_CODECS**

```c
select SND_SOC_CX0X72X if I2C
```

7. **Make sure SND_SOC_CX2X72X is selected.**

### Instantiate the Codec Device ###

Unlike PCI or USB devices, the audio codec is a platform device which is not enumerated at the hardware level. Instead, the software must recognize the device that is connected on each I2C bus, and the address that is being used. There are two approaches to ensuring that the OS identifies where the I2S codec is located.

- Using Device Tree

- Using Board File


#### a. Using Device Tree ####
You can find the codec binding document at:
<kernel>[/Documentation/devicetree/bindings/sound/CX2072X.txt](https://github.com/conexant/codec_drivers/blob/rpi-4.4.y/Documentation/devicetree/bindings/sound/cx2072x.txt) on backport branches list above.

Example:
```c
codec: cx20721@33 {
	/* necessary */
	compatible = "cnxt,cx20721";
	reg = <0x33>;
	status = "okay";
	/* options, add it if Mclk is from SoC */
	clocks = <&sco>; /* clock source, it is better for CX2X72X codec controlling itself */
	clock-names = "mclk";
};
```

Add the above code into your device tree according to your board dts file.

For Rpi, this should be at <kernel>/arch/arm/boot/dts/overlays/rpi-xxx.dts

Here is the reference [arch/arm/boot/dts/overlays/rpi-cxsmartspk-i2s-overlay.dts](https://github.com/conexant/codec_drivers/blob/rpi-4.4.y/arch/arm/boot/dts/overlays/rpi-cxsmartspk-i2s-overlay.dts)

#### b. Using Board File ####

If the kernel version does not support the device tree, then you must initiate the I2S codec device using the board file. The location of the board file should be at <kernel>/arch/arm/mach-xxx/, where `xxx` is the name of SoC.
Use the following information to Instantiate the I2S codec device.

| Type        | Value                  |
| ----------- | ---------------------- |
| I2C Address | `0x33h`                |
| I2C ID      | `cx20721` or `cx20723` |

### Adding ASoC Machine Driver  ###
The purpose of the machine driver is to glue the ASoC platform and the ASoC codec driver together. The location of the machine driver files should be at <kernel>/sound/soc/<SoC Name>

e.g. For Raspberry Pi - this is located at <kernel>/sound/soc/bcm/

You can use the existing machine driver or you can develop an entirely new machine driver instead. Furthermore, the current kernel version (kernel 4.1 later) provides the generic ASoC machine driver - `simple card` driver. This enables you to modify the machine configuration via the device tree without any code changes.

The following lists two approaches for adding machine driver:

- Using simple-card driver
- Using existing machine driver 

#### a. Using ASoC simple-card driver

The `simple-card` driver is located at:

```c
<kernel>/sound/soc/generic/simple-card.c
```

Enable the `simple-card` sound card module via "make menuconfig"

![menuconfig](https://user-images.githubusercontent.com/25654620/52042051-1ed32200-2577-11e9-8e92-bc493e27458d.png)

Then add the following into the default configuration file (e.g. <your board>_defconfig )

```c
CONFIG_SND_SIMPLE_CARD=m
```

Then add the following into the device tree for  `simple-card` driver configuration.

There are two use cases that you can use on your board.



**Case 1:** Use Synaptics Voice DSP (e.g. CX2092X) as the I2S master to provide BLK and LRCK

The block diagram is shown below:

![case1](https://user-images.githubusercontent.com/25654620/52041784-5e4d3e80-2576-11e9-98ac-55921fc69467.png)

Configure **Case 1** settings using the device tree:
```c
sound0: sound0@0 {
    compatible = "simple-audio-card";
    simple-audio-card,name = "cx-smart-speaker"; /* Strongly recommend use this name, it can be communacated by thin client. If you change the name, you have to change thin cilent app as well */
     simple-audio-card,format = "i2s";
     simple-audio-card,widgets =
     "Headphone", "Headphones",
     "Speaker", "Speakers";
     simple-audio-card,routing =
     "Headphones", "PORTA",
     "Speakers", "PORTG";
     simple-audio-card,bitclock-master = <&sound0_master>;     /* bclk source */
     simple-audio-card,frame-master = <&sound0_master>;  /* frame sync source */
     simple-audio-card,hp-det-gpio = <&gpio 25 1>; /* headphone detection pin */
     
     simple-audio-card,cpu {
             sound-dai = <&i2s>;
     };

     sound0_master: simple-audio-card,codec {
             sound-dai = <&cx20721 1>;
             system-clock-frequency = <12288000>; /* MCLK freq */
     };

};
```



**Case 2:** Use SoC (e.g. BCM2709) as the I2S master to provide BLK and LRCK.

The block diagram is shown below:

![case2](https://user-images.githubusercontent.com/25654620/52041792-6907d380-2576-11e9-90c9-0d7a7d364b9b.png)

Configure **Case 2** settings using the device tree:
```c
sound0: sound0@0 {
    compatible = "simple-audio-card";
    simple-audio-card,name = "cx-smart-speaker"; /* Strongly recommend use this name, it can be communacated by thin client. If you change the name, you have to change thin cilent app as well */
     simple-audio-card,format = "i2s";
     simple-audio-card,widgets =
     "Headphone", "Headphones",
     "Speaker", "Speakers";
     simple-audio-card,routing =
     "Headphones", "PORTA",
     "Speakers", "PORTG";
     simple-audio-card,bitclock-master = <&sound0_master>;     /* bclk source */
     simple-audio-card,frame-master = <&sound0_master>;  /* frame sync source */
     simple-audio-card,hp-det-gpio = <&gpio 25 1>; /* headphone detection pin */
     
     sound0_master: simple-audio-card,cpu {
             sound-dai = <&i2s>;
     };

     simple-audio-card,codec {
             sound-dai = <&cx20721 1>;
             system-clock-frequency = <12288000>; /* Configure MCLK freq */
     };

};
```

#### b. Using existing machine driver on your board

If your embedded board/platform cannot support a `simple-card` driver, you must create or modify an existing machine driver as follows.

1. **Add snd_soc_dai_link and configure the audio serial port format**

   As mentioned in the simple audio card approach, there are two cases that describe how you can use your board.

   

**Case 1:** Use the Synaptics Voice DSP (e.g. CX2092X) as the I2S master to provide BLK and LRCK.

```c
   static struct snd_soc_dai_link cxsmtspk_pi_soundcard_dai = {
   	.codec_dai_name = "CX2072X-dsp",
   	.dai_fmt = SND_SOC_DAIFMT_I2S | SND_SOC_DAIFMT_CBM_CFM |
   		   SND_SOC_DAIFMT_NB_NF,
   	…SKIP…
   };
```

 

**Case 2:** Use the SoC (e.g. BCM2709) as the I2S master to provide BLK and LRCK.

```c
   static struct snd_soc_dai_link cxsmtspk_pi_soundcard_dai = {
   	.codec_dai_name = "CX2072X-dsp",
   	.dai_fmt = SND_SOC_DAIFMT_I2S | SND_SOC_DAIFMT_CBS_CFS |
   		   SND_SOC_DAIFMT_NB_NF,
   	…SKIP…
   };
```



The following lists other supported audio serial formats.

 Data format should be one of the following modes:

|          Flag          |        Description        |
| -------------------- | ----------------------- |
|   SND_SOC_DAIFMT_I2S   |         I2S mode          |
| SND_SOC_DAIFMT_RIGHT_J |   Right Justified mode    |
| SND_SOC_DAIFMT_LEFT_J  |    Left Justified mode    |
|  SND_SOC_DAIFMT_DSP_A  | Data MSB after FRM LRC |
|  SND_SOC_DAIFMT_DSP_B  | Data MSB during FRM LRC |

Clock source should be one of the following modes:

|          Flag          |        Description        |
| -------------------- | ----------------------- |
| SND_SOC_DAIFMT_CBS_CFS   |        CX2X72X is I2S slave          |
| SND_SOC_DAIFMT_CBM_CFM |   CX2X72X is I2S master   |

Clock type should be one of the following modes:

|          Flag          |        Description        |
| -------------------- | ----------------------- |
|   SND_SOC_DAIFMT_NB_NF   |         Normal bit clock + frame sync          |
| SND_SOC_DAIFMT_NB_IF |   Normal bit clock + invert Frame    |
| SND_SOC_DAIFMT_IB_NF  |    Invert bit clock + normal frame    |
|  SND_SOC_DAIFMT_IB_IF  | Invert bit clock + invert frame |

2. **Configure DAPM widgets**
```c
/* Machine dapm widgets */
static const struct snd_soc_dapm_widget cxsmtspk_pi_dapm_widgets[] = {
	SND_SOC_DAPM_HP("Headphones", NULL),
	SND_SOC_DAPM_SPK("Speakers", NULL),
};
```
3. **Configure DAPM routing**
```c
/* machine audio routing to the codec pins */
static const struct snd_soc_dapm_route cxsmtspk_audio_map[] = {
	{"Headphones", NULL, "PORTA"},
	{"Speakers", NULL, "PORTG"},
};
```
4. **Configure MCLK frequency**
```c
/* Setting codec MCLK frequency */
snd_soc_dai_set_sysclk(codec_dai, 1, CX2072X_MCLK_EXTERNAL_PLL, SND_SOC_CLOCK_IN);
```

## Testing
If the driver is porting properly, you can see the card info by using the following command:

```shell
root@raspberrypi:~ aplay -l
```

The following shows a representative example, where `cx-smart-speaker` is the sound card name.

```shell
**** List of PLAYBACK Hardware Devices ****
card 0: cxsmartspeaker [cx-smart-speaker], deivce 0: xxxxx
....
```

You can play any wave file using the following command.

```shell
root@raspberrypi:~# aplay -Dhw:0 test.wav
```
The above-listed '0' shows the card number returned after entering "aplay -l"

## Amixer commands

The following commands show how to set up audio routing on the board:
- **Playback through Port A**
```shell
amixer sset ‘PortA Mux’ ‘DAC1 Switch’
```
- **Playback through Port G**
```shell
amixer sset ‘PortG Mux’ ‘DAC2 Switch’
```
- **Sets DAC gain**
```shell
amixer sset 'DAC1 Volume' 74,74       # Set DAC1 gain to max, range from 0 to 74
amixer sset 'DAC2 Volume' 0,0         # Set DAC2 gain to mute, range from 0 to 74
```

- **Sets I2S RX data enabled/disabled to DAC**
```shell
amixer sset 'I2S DAC1L Switch' on       # Set RX data to DAC1L enabled
amixer sset 'I2S DAC1R Switch' on       # Set RX data to DAC1R enabled
amixer sset 'I2S DAC2L Switch'’ on       # Set RX data to DAC2L enabled
amixer sset 'I2S DAC2R Switch'’ on       # Set RX data to DAC2R enabled
```
- **Enable/Disable EQ, DRC effect**

```shell
amixer sset ‘EQ Switch’ 1       # Enable EQ
amixer sset ‘EQ Switch’ 0       # Disable EQ

amixer sset ‘DRC Switch’ 1       # Enable DRC
amixer sset ‘DRC Switch’ 0       # Disable DRC
```



## Troubleshooting

The following lists common issues that may be encountered when using the porting driver:
1. **How do I check if the codec driver has been instantiated?**



   e.g. Check if CX2072X driver has been instantiated, 

   using the command `cat /sys/kernel/debug/asoc/dais`

   you can see the codec DAI information like:

   ```cl
   CX2072X-dsp
   CX2072X-hifi
   ```
   ....

   or check the output of  `cat /proc/asound/cards`  and see something like:

   ```shell 0 [cxsmartspeakr] : xxxxxxx xxxxxxxxxxxxx```



2. **What is the difference between DAI names? Which one should I select?**
    In the current CX2X72X codec driver, the following settings are available for the codec DAI name:

| CX2X72X DAI                             |   Description      |
| --------------------------------------- | ---------------------- |
| CX2072X-hifi                            | Used for connecting to SoC only |
| CX2072X-dsp                           | Used for enabling AEC reference with DSP processing |


For the smart speaker application, you must use "CX2072X-dsp". Based on this setting, this will enable the routing path for echo reference data automatically.

3. **How do I dump all CX2X72X registers?**

   Assuming you are using the I2C-1 bus, use the command: 

   ```shell cat /sys/kernel/debug/regmap/1-0033/registers ```


4. **How do I display the driver version that is being used?**

   Use the command "dmesg" and find the following log:


   ```shell CX2072X 1-0033: driver version: 4.4.xx ```


## References
[ALSA SoC project] (https://www.alsa-project.org/main/index.php/ASoC)

[ASoC Kerenl documentation] (https://www.kernel.org/doc/html/v4.10/sound/soc/overview.html)

[ASoC: Supporting Audio on an Embedded Board] (http://events.linuxfoundation.org/sites/events/files/slides/belloni-alsa-asoc_0.pdf)

# Introduction

This repository aims to maintain Synaptics I2S audio device drivers to the existing kernel versions. We created new branches based on old kernel version branches for storing I2S audio driver and also other components that are required.

Furthermore, the code driver is cross-version/platform. Not all kernel versions are tested. But if you can't find the kernel version you are using in backport branches, you still can use codec code driver from ANY backport branch. The oldest supported kernel version is  `3.10` currently.

**This tree contains many more SoC CPU and CODEC drivers than the mainline Linux kernel and is used for the development of new ASoC features and drivers.**

- [Introduction](#introduction)
  * [Backport Branches](#backport-branches)
  * [Tested Kernel Versions](#tested-kernel-versions)
- [CX2072X I2S Codec Porting Guide](#cx2072x-i2s-codec-porting-guide)
  * [Overview](#overview)
  * [CX2072X Block Diagram](#cx2072x-block-diagram)
  * [CX2072X Features](#cx2072x-features)
  * [CX2072X Driver](#cx2072x-driver)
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

Backport branch names are in the format `SSS-vN.W.y`, where `SSS` are three-letter acronym of SoC board name. e.g.  `bbb` is "Beagle Bone Black", `N.W` are the base Linux kernel version for this branch.



| backport branch | The base of kernel branch |  SoC board name   |     CX2072X driver      |
| :-------------: | :-----------------------: | :---------------: | :---------------------: |
|  `bbb-v3.14.y`  |          v3.14.y          | Beagle Bone Black |        Available        |
|  `rpi-v4.4.y`   |          v4.4.y           | Raspberry Pi 2/3  |        Available        |
|  `bbb-v4.4.y`   |          v4.4.y           | Beagle Bone Black |        Available        |
|  `rpi-v4.9.y`   |          v4.9.y           | Raspberry Pi 2/3  | Available in the future |


## Tested Kernel Versions
The following are kernel versions we have tested.

| Kernel Version | CX2072X driver |
| :------------: | :------------: |
|     `3.10`     |     Tested     |
|     `3.14`     |     Tested     |
|     `4.1`      |     Tested     |
|     `4.4`      |     Tested     |
|     `4.9`      |     Tested     |
|     `4.10`     |     Tested     |
|     `4.11`     |     Tested     |

# CX2072X I2S Codec Porting Guide
This is porting guide of - How to enable Synaptics CX2072X Audio Codec on Linux platform.

## Overview

CX2072X is an ultra-low power hifi codec with 2-watt Class-D amplifier. It also features fully programmable parametric EQ and DRC can be used in playback for getting better sound effect. CX2072X provides I2S interface can be used to transmit and receive audio data. and I2C interface can be used to control device.


## CX2072X Block Diagram
Below is the block diagram of CX2072X I2S Audio Codec.

Note that this block diagram below doesn’t contain all components, but only components is used by driver.
![CX2072X Diagram](https://github.com/AimarLiu123/imgs/blob/master/cx2072x_diagram.png)

## CX2072X Features

- Jack sense with headset/headphone detection

- Stereo headphone output (Port A)

- 2 W Class-D speaker output with SpeakerShield (Port G)

- Stereo analog line output (Port E)

- Stereo analog line/mic in input (Port B)

- Stereo digital Mic input (Port C)

- Headset Mic input (Port D)

- Auto power saving

- Speaker DSP (DRC/EQ)

- Supported sample rate: 48Khz

- Supported Loop-back feature for Acoustic Echo Cancellation (AEC) application

## CX2072X Driver

This section gives a step by step guide for porting CX2072X audio codec to Linux kernel `4.4`. but the concepts can be applied to any kernel after kernel `3.10`

This section describes the procedure to compile and integrate all the required software components

### Source Files ###

The files associated with this device are:

- [sound/soc/codecs/cx2072x.c](https://github.com/conexant/codec_drivers/blob/rpi-4.4.y/sound/soc/codecs/cx2072x.c)

- [sound/soc/codecs/cx2072x.h](https://github.com/conexant/codec_drivers/blob/rpi-4.4.y/sound/soc/codecs/cx2072x.h)

- [Documentation/devicetree/bindings/sound/cnxt,cx2072x.txt](https://github.com/conexant/codec_drivers/blob/rpi-4.4.y/Documentation/devicetree/bindings/sound/cnxt%2Ccx2072x.txt)

### Adding Codec Driver Module to Linux Kernel ###
1. **Put driver files 'cx2072x.c' and 'cx2072x.h' at <kernel>/sound/soc/codecs**

2. **Open & edit <kernel>/sound/soc/codecs/Makefile**

3. **Add the following statement into Makefile**

```
snd-soc-cx2072x-objs := cx2072x.o

obj-$(CONFIG_SND_SOC_CX2072X)   += snd-soc-cx2072x.o
```

4. **Open & edit <kernel>/sound/soc/Kconfig**

5. **Add new driver options**

```
config SND_SOC_CX2072X
	tristate "Synaptics CX2072X CODEC"
 	depends on I2C
```
6. **Add the following statement within SND_SOC_ALL_CODECS**

```
select SND_SOC_CX2072X if I2C
```

7. Make SND_SOC_CX2072X is selected.

### Instantiate the Codec Device ###

Unlike PCI or USB devices. The audio codec is a platform device which is not enumerated at hardware level. Instead, software must know which device are connected on each I2C bus, and what address are using. There are two approaches to have OS knows where I2S codec is.

a. Using Device Tree

b. Using Board File

#### a. Using Device Tree ####
You can find the codec binding document at:
<kernel>[/Documentation/devicetree/bindings/sound/cnxt,cx2072x.txt](https://github.com/conexant/codec_drivers/blob/rpi-4.4.y/Documentation/devicetree/bindings/sound/cnxt%2Ccx2072x.txt) on backport branches list above.

Example:
```
codec: cx20721@33 {
	/* necessary */
	compatible = "cnxt,cx20721";
	reg = <0x33>;
	status = "okay";
	/* options, add it if Mclk is from SoC */
	clocks = <&sco>; /* clock source, it is better for cx2072x codec controlling itself */
	clock-names = "mclk";
};
```

Adding above into your device tree according to your board dts file.

For Rpi, it should be at <kernel>/arch/arm/boot/dts/overlays/rpi-xxx.dts

#### b. Using Board File ####

If kernel version doesn't support Device Tree, then you need to initiate the I2S codec device through board file. The location of board file should be at <kernel>/arch/arm/mach-xxx/, where `xxx` is the name of SoC.
Please use the following information to Instantiate the I2S codec device.

| Type        | Value                  |
| ----------- | ---------------------- |
| I2C Address | `0x33h`                |
| I2C ID      | `cx20721` or `cx20723` |

### Adding ASoC Machine Driver  ###
The main purpose of Machine is to glue the ASoC platform and ASoC codec driver together. The location of the machine driver files should be at <kernel>/sound/soc/<SoC Name>

e.g. For Raspberry Pi - it is at <kernel>/sound/soc/bcm/

Basically, we suggested that you can utilize the existing machine driver or you can develop entirely new machine driver instead. Furthermore, for the latest of kernel version (kernel 4.1 later) which provides the generic ASoC machine driver - `simple card` driver which allow you to configure the machine configuration via device tree without any code change needed.

The followings are two approaches we mentioned above for adding machine driver:

- a. Using simple-card driver
- b. Using existing machine driver 

#### a. Using ASoC simple-card driver

The `simple-card` driver is put at

```
<kernel>/sound/soc/generic/simple-card.c
```

Enable `simple-card` sound card module via "make menuconfig"

![menuconfig](https://github.com/AimarLiu123/imgs/blob/master/menuconfig.png)

Or add the follows into the default configuration file (e.g. <your board>_defconfig )
```
CONFIG_SND_SIMPLE_CARD=m
```

Then add the follows into device tree for  `simple-card` driver configuration.

Basically, there are 2 use cases that you might use on your board.



**Case 1:** Use Synaptics Voice DSP (e.g. CX2092X) as I2S master to provide BLK and LRCK

The block diagram is shown below:

![case1](https://github.com/AimarLiu123/imgs/blob/master/case1.png)

Configure **Case 1** through device tree:
```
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



**Case 2:** Use SoC (e.g. BCM2709) as I2S master to provide BLK and LRCK

The block diagram is shown below:

![case2](https://github.com/AimarLiu123/imgs/blob/master/case2.png)

Configure **Case 2** through device tree:
```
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

If your embedded board/platform cannot support `simple-card` driver, you have to create or modify existing machine driver as follows.

1. **Add snd_soc_dai_link and configure the audio serial port format**

   As we mentioned in simple audio card approach. There are 2 cases that you might use on your board.

   

**Case 1:** Use Synaptics Voice DSP (e.g. CX2092X) as I2S master to provide BLK and LRCK

```c
   static struct snd_soc_dai_link cxsmtspk_pi_soundcard_dai = {
   	.codec_dai_name = "cx2072x-dsp",
   	.dai_fmt = SND_SOC_DAIFMT_I2S | SND_SOC_DAIFMT_CBM_CFM |
   		   SND_SOC_DAIFMT_NB_NF,
   	…SKIP…
   };
```

 

**Case 2:** Use SoC (e.g. BCM2709) as I2S master to provide BLK and LRCK

```c
   static struct snd_soc_dai_link cxsmtspk_pi_soundcard_dai = {
   	.codec_dai_name = "cx2072x-dsp",
   	.dai_fmt = SND_SOC_DAIFMT_I2S | SND_SOC_DAIFMT_CBS_CFS |
   		   SND_SOC_DAIFMT_NB_NF,
   	…SKIP…
   };
```



We also list other supported audio serial format.

 Data format should be one of below:

|          Flag          |        Description        |
| -------------------- | ----------------------- |
|   SND_SOC_DAIFMT_I2S   |         I2S mode          |
| SND_SOC_DAIFMT_RIGHT_J |   Right Justified mode    |
| SND_SOC_DAIFMT_LEFT_J  |    Left Justified mode    |
|  SND_SOC_DAIFMT_DSP_A  | Data MSB after FRM LRC |
|  SND_SOC_DAIFMT_DSP_B  | Data MSB during FRM LRC |

Clock source should be one of below:

|          Flag          |        Description        |
| -------------------- | ----------------------- |
| SND_SOC_DAIFMT_CBS_CFS   |        CX2072X is I2S slave          |
| SND_SOC_DAIFMT_CBM_CFM |   CX2072X is I2S master   |

Clock type should be one of below:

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
If driver is porting properly, you can see the card info with using the command:

```
root@raspberrypi:~ aplay -l
```

You will see the info as follows, where `cx-smart-speaker` is the sound card name.

```
**** List of PLAYBACK Hardware Devices ****
card 0: cxsmartspeaker [cx-smart-speaker], deivce 0: xxxxx
....
```

You also can play any wave file with using the command.

```
root@raspberrypi:~# aplay -Dhw:0 test.wav
```
Above '0' means the card number that we got from  "aplay -l"

## Amixer commands

Setting up the audio routing on the board.
- **Playback through Port A**
```
amixer sset ‘PortA Mux’ ‘DAC1 Switch’
```
- **Playback through Port G**
```
amixer sset ‘PortG Mux’ ‘DAC2 Switch’
```
- **Sets DAC gain**
```
amixer sset 'DAC1 Volume' 74,74       # Set DAC1 gain to max, range from 0 to 74
amixer sset 'DAC2 Volume' 0,0         # Set DAC2 gain to mute, range from 0 to 74
```

- **Sets I2S RX data enabled/disabled to DAC**
```
amixer sset 'I2S DAC1L Switch' on       # Set RX data to DAC1L enabled
amixer sset 'I2S DAC1R Switch' on       # Set RX data to DAC1R enabled
amixer sset 'I2S DAC2L Switch'’ on       # Set RX data to DAC2L enabled
amixer sset 'I2S DAC2R Switch'’ on       # Set RX data to DAC2R enabled
```
- **Enable/Disable EQ, DRC effect**

```
amixer sset ‘EQ Switch’ 1       # Enable EQ
amixer sset ‘EQ Switch’ 0       # Disable EQ

amixer sset ‘DRC Switch’ 1       # Enable DRC
amixer sset ‘DRC Switch’ 0       # Disable DRC
```



## Troubleshooting

Here we list some common issues might be encountered when porting driver:
1. **How to check if codec driver has been instantiated?**



   e.g. Check if CX2072x driver has been instantiated,

   using the command `cat /sys/kernel/debug/asoc/dais`

   you can see the codec DAI information like:

   `cx2072x-dsp`

   `cx2072x-hifi`

   ....

   or check the output of  `cat /proc/asound/cards`  and see something like:

   `0 [cxsmartspeakr] : xxxxxxx xxxxxxxxxxxxx`



2. **What's the difference of DAI name? Which one you need?**
  In the current CX2072X codec driver, we have two settings for codec DAI name as follows:

| CX2072X DAI                             |   Description      |
| --------------------------------------- | ---------------------- |
| cx2072x-hifi                            | Used for connecting to SoC only |
| cx2072x-dsp                           | Used for enabling AEC reference with DSP processing |

	For the smart speaker application, you have to use "cx2072x-dsp". Based on this setting, it will enable the routing path for echo reference data automatically.

3. **How to dump all registers of CX2072X?**

   Assumes that you are using I2C-1 bus, please use the command `cat /sys/kernel/debug/regmap/1-0033/registers`

   ​



4. **How to display what driver version you are using?**

   Please use the command `dmesg` and find the following log:

   `cx2072x 1-0033: driver version: 4.4.xx`

   ​

## References
[ALSA SoC project] (https://www.alsa-project.org/main/index.php/ASoC)

[ASoC Kerenl documentation] (https://www.kernel.org/doc/html/v4.10/sound/soc/overview.html)

[ASoC: Supporting Audio on an Embedded Board] (http://events.linuxfoundation.org/sites/events/files/slides/belloni-alsa-asoc_0.pdf)

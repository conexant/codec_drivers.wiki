# Introduction

This repository is used to maintain Synaptics I2S audio device drivers with legacy kernel versions. New kernel version branches, based on legacy kernel version branches, were also created for storing backport I2S audio drivers and other required components.

The objective of this content is to show you how to enable a CX2092X device under Linux. Not all kernel versions are tested. However, if you cannot locate your kernel version in the backport branches, you still can use codec code from ANY backport branch. The supported kernel version is currently  `4.4`.


***

## Backport Branches

Backport branch names use the convention `SSS-vN.W.y`, where `SSS` is a three-letter acronym for the SoC board name. e.g.  `bbb` is "Beagle Bone Black", `N.W` is the base Linux kernel version for this branch.


| backport branch | The base of kernel branch |  SoC board name  | dmic driver |
| :-------------: | :-----------------------: | :--------------: | :---------: |
|  `rpi-v4.4.y`   |          v4.4.y           | Raspberry Pi 2/3 |  Available  |


## Tested Kernel Versions
The following shows the kernel version that has been tested.

| Kernel Version | dmic driver |
| :------------: | :---------: |
|     `4.4`      |   Tested    |


# Using the CX20921/20924 Voice Input processor under Linux


The CX20921/20924 is a high-performance Far Field Voice Input Processor SoC. 

### CX20921/20924 Specifications

- I2S interface
- I2C control interface
- 4-microphone (CX20924) or 2-microphone input (CX20921)
- GPIO wake-up pin
- Dual core 32-bits hardware DSP

**Note:** The I2S format is configured by the CX20921/20924 firmware. A custom or vendor-supplied driver to configure the hardware is not required. An existing generic dmic driver can be used to enable the device under Linux. 

This section describes the procedure to compile and integrate all the required software components.

### Source Files ###

The files associated with the porting are: 

- sound/soc/codecs/dmic.c (the default driver has existed since kernel 2.6)


### Enable the DMIC driver to Linux Kernel ###
The DMIC driver can be loaded by enabling the kernel option using a command such as `make menuconfig`

```c 
CONFIG_SND_SOC_DMIC
```

### Instantiate the Codec Device

Unlike PCI or USB devices, the audio codec is a platform device which is not enumerated at the hardware level. Instead, the software must recognize the device that is connected on the system. There are two approaches to ensuring that the OS identifies where the I2S codec is located.

- Using Device Tree
- Using Board File

#### a. Using Device Tree ####
Example:
```c
dmic_codec: dmic@0 {
		#sound-dai-cells = <0>;
		compatible = "dmic-codec";
		status = "okay"
};
```

Add the above code into your device tree according to your board dts file.

For Rpi, this should be at <kernel>/arch/arm/boot/dts/overlays/rpi-xxx.dts 

**Important:** Add the following information to initiate the I2S codec device using the device tree approach if your Linux kernel version is previous to the  4.14 version.

1. ##### Open and edit ```c <kernel>/sound/soc/codecs/dmic.c ```

2. #####  Locate the platform_driver struct and add the declaration".of_match_table = dmic_dev_match" in the struct.

3. ##### Add the following declarations in the driver:
```c
static const struct of_device_id dmic_dev_match[] = {
        { .compatible = "dmic-codec", },
        {}
​};
MODULE_DEVICE_TABLE(of, dmic_dev_match);
```
4. ##### The final result should resemble:

```c
static const struct of_device_id dmic_dev_match[] = {
        { .compatible = "dmic-codec", },
        {}
};
MODULE_DEVICE_TABLE(of, dmic_dev_match);

static struct platform_driver dmic_driver = {
        .driver = {
                .name = "dmic-codec",
                .of_match_table = dmic_dev_match,
        },
        .probe = dmic_dev_probe,
        .remove = dmic_dev_remove,
};
```

#### b. Using Board File ####

If the kernel version does not support the device tree, then you must initiate the I2S codec device through the board file. The location of the board file should be at <kernel>/arch/arm/mach-xxx/, where `xxx` is the name of the SoC.
Use the following information to instantiate the I2S codec device.

Example:

```c
static struct platform_device xxx_dmic = {
	.name		= "dmic-codec",
};
```

### Adding ASoC Machine Driver

The purpose of the machine driver is to glue the ASoC platform and the ASoC codec driver together. The location of the machine driver files should be at /sound/soc/

e.g. For Raspberry Pi - this is located at /sound/soc/bcm/

You can use the existing machine driver or you can develop an entirely new machine driver instead. Furthermore, the current kernel version (kernel 4.1 or later) provides the generic ASoC machine driver - `simple card` driver. This enables you to modify the machine configuration via the device tree without any code changes.

The following lists two approaches for adding a machine driver:

- Using generic simple-card driver
- Using existing machine driver

#### a. Using ASoC simple-card driver

The `simple-card` driver is located at:

```shell
<kernel>/sound/soc/generic/simple-card.c
```

Enable `simple-card` sound card module support via "make menuconfig"

![menuconfig](https://user-images.githubusercontent.com/25654620/51509923-e4121100-1e35-11e9-94a5-ddb41b633cd7.png)

Then add the following into the device tree for the `simple-card` driver configuration.
**Note:** The CX20921/20924 must be the I2S master which supplies the I2S Bit Clock and I2S Frame Sync clocks.


Example device tree:

```c
sound: sound@0 {
		compatible = "simple-audio-card";
		simple-audio-card,name = "cx-smart-cx2092x";
         simple-audio-card,format = "i2s";
         simple-audio-card,bitclock-master = <&dailink0_master>;
         simple-audio-card,frame-master = <&dailink0_master>;
         status = "okay";
         /* I2S1 - CX2092X-AIF */
         simple-audio-card,cpu {
         		/* please confirm the name of your platform i2s controller
         		 * to instead of the <&i2s>.
         		 */
         		sound-dai = <&i2s>;
         };
         dailink0_master: simple-audio-card,codec {
                 sound-dai = <&dmic_codec>;
         };
};
```



#### b. Using existing machine driver on your board

If your embedded board/platform does not support a `simple-card` driver, you must create or modify an existing machine driver as follows.

1. **Add snd_soc_dai_link and configure the audio serial port format**

   As mentioned in the simple audio card approach, the following describes a representative case that shows how you can use your board.

The CX20921/20924 must be configured as an I2S master to provide a I2S bit clock and frame sync clocks.

```c
static struct snd_soc_dai_link cxsmtspk_pi_soundcard_dai = {
        …SKIP…
 	.codec_dai_name = "dmic-codec",
	.dai_fmt = SND_SOC_DAIFMT_I2S | SND_SOC_DAIFMT_CBM_CFM |
   		   SND_SOC_DAIFMT_NB_NF,
   	…SKIP…
};
```

The following lists other supported audio serial formats.

Data format should be one of the following:

| Flag               | Description |
| ------------------ | ----------- |
| SND_SOC_DAIFMT_I2S | I2S mode    |

Clock source should be one of the following:

| Flag                   | Description           |
| ---------------------- | --------------------- |
| SND_SOC_DAIFMT_CBM_CFM | CX2092X is I2S master |

Clock type should be one of the following:

| Flag                 | Description                     |
| -------------------- | ------------------------------- |
| SND_SOC_DAIFMT_NB_NF | Normal bit clock + frame sync   |
| SND_SOC_DAIFMT_NB_IF | Normal bit clock + invert Frame |

## Testing

If the driver is porting properly, you can see the card information using the following command:

```shell
root@raspberrypi:~ arecord -l
```

The following shows an example of the resulting information, where `cx-smart-cx2092x` is the sound card name.

```shell
**** List of CAPTURE Hardware Devices ****
card 0: cxsmartcx2092x [cx-smart-cx2092x], deivce 0: xxxxx
....
```

You can capture a sample format using a command such as:

```shell
root@raspberrypi:~# arecord -Dhw:0 -c2 -f32S_LE -r16000 test.wav
```

The above-listed '0' shows the card number returned after entering "arecord -l" 
   

## References
[ALSA SoC project] (https://www.alsa-project.org/main/index.php/ASoC)

[ASoC Kerenl documentation] (https://www.kernel.org/doc/html/v4.10/sound/soc/overview.html)

[ASoC: Supporting Audio on an Embedded Board] (http://events.linuxfoundation.org/sites/events/files/slides/belloni-alsa-asoc_0.pdf)
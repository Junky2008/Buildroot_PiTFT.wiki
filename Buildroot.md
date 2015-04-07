# Buildroot

## Intro

First of all Buildroot has to be installed, I personally use the repository from school:
[`EL32_Buildroot`](https://github.com/fhict/el32-buildroot/blob/master/README.md)

But feel free to use any other Buildroot version as they probably are newer
> note that using another version of Buildroot may have other options.

Follow the instruction on the readme in the GitHub repository for the RaspberryPi before continuing.

## patch

Now There are two patches and several settings to apply:

### fbtft
First, exit the el32-buildroot directory and download the patch:
> `wget -O v3-linux-add-fbtft-kernel-extension.patch https://patchwork.ozlabs.org/patch/425126/mbox/`

Then, apply the patch:<br>
> `cd el32-buildroot`<br>
> `patch -p 1 < ../v3-linux-add-fbtft-kernel-extension.patch`

The patch will have an error, this is quickly fixed by entering the directory `packages/video` and adding `x` to the `Config.in` file.

### stmpe_device
Then the stmpe_device driver needs to be added, the file `dtmpe_device.c` can be downloaded from [`Notro`](https://github.com/notro/fbtft_tools/tree/master/stmpe_device).

Place it in `output/build/Linux-rpi-3.6.y/drivers/input/touchscreen`

Then edit the Makefile and add the line `obj-$(CONFIG_TOUCHSCREEN_STMPE_DEVICE) += stmpe_device.o`

Then edit the Kconfig file and add under the configuration option TOUCHSCREEN_STMPE the following:

> Config TOUCHSCREEN_STMPE_DEVICE<br>
> a<br>
> a<br>
> a

### Settings
Now enter the menuconfig `make menuconfig` and select the following settings:

> Kernel -> Linux Kernel Extensions -> [X] fbtft patch<br>
> Target packages -><br>
>     Text editors and viewers -><br>
>         [X] nano<br>
>         [X]    optimize for size<br>


build with the new settings and enter the Linux menuconfig `make Linux-menuconfig` and select the following settings:

[]

Then build with the new settings and copy the rpi.img to a SDcard to be tested on the RaspberryPi.

## Testing
On the RaspberryPi login with the username `root` with the password `root`. Then enable the fbtft driver by typing:
> modprobe fbtft_device name=pitft rotate=90

Then enable the touchscreen with:
> modprobe stmpe_device cs=1 chip=stmpe610 blocks=gpio,ts irq-pullup irq-gpio=24 irq-base=150 []

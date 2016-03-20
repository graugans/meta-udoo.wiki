# CAN
![CAN PINOut Source UDOO Schematics](https://raw.githubusercontent.com/wiki/graugans/meta-udoo/img/UDOONeoCAN.png)

# I2C

## Available I2C busses

![Source UDOO Docs](https://raw.githubusercontent.com/UDOOboard/Neo-Docs/master/img/gionji/DOCS_i2c_channels.JPG)

For more details on PIN out and options check the [UDOO Docs](http://www.udoo.org/docs-neo/Hardware_&_Accessories/I2C_bus.html)

### I2C1 
- (0x08) Connected to the Power management integrated circuit (PMIC) [MC32PF3000A3EP](http://cache.nxp.com/files/analog/doc/data_sheet/PF3000.pdf)
- Connected to CN3 (LVDS)
- Connected to J11 (JTAG)


### I2C2
- The I2C interface number 2 is dedicated to the [BRICKS](http://www.udoo.org/docs-neo/Hardware_&_Accessories/Bricks_snap_in_sensors.html) connector.

### I2C3
- (0x70 HDMI i2C EDID / 0x34 HDMI CEC) Connected to the [TDA19988](http://www.mouser.com/catalog/specsheets/NXP_TDA19988.pdf) HDMI Transmitter

### I2C4
- (0x20) Connected to the on board 3-Axis Digital Angular Rate
Gyroscope [FXAS21002CQR1](http://www.nxp.com/files/sensors/doc/data_sheet/FXAS21002.pdf)
- (0x1E) Connected to the on board  6-Axis Sensor with Integrated Linear Accelerometer and Magnetometer [FXOS8700CQ](https://developer.mbed.org/media/uploads/GregC/fxos8700cq_ds_rev6.pdf)

## Accessing i2c from U-boot

When in U-Boot you can fiddle around with i2c. When accessing the i2c bus from U-Boot no driver occupies the I2C bus. In linux for example the HDMI driver blocks I2C3 for the EDID EEPROM readout. 

To get an overview of the possible commands just execute ``i2c`` from U-Boot promt.

```
=> i2c
i2c - I2C sub-system

Usage:
i2c bus [muxtype:muxaddr:muxchannel] - show I2C bus info
crc32 chip address[.0, .1, .2] count - compute CRC32 checksum
i2c dev [dev] - show or set current I2C bus
i2c loop chip address[.0, .1, .2] [# of objects] - looping read of device
i2c md chip address[.0, .1, .2] [# of objects] - read from I2C device
i2c mm chip address[.0, .1, .2] - write to I2C device (auto-incrementing)
i2c mw chip address[.0, .1, .2] value [count] - write to I2C device (fill)
i2c nm chip address[.0, .1, .2] - write to I2C device (constant address)
i2c probe [address] - test for and show device(s) on the I2C bus
i2c read chip address[.0, .1, .2] length memaddress - read to memory
i2c write memaddress chip address[.0, .1, .2] length [-s] - write memory
          to I2C; the -s option selects bulk write in a single transaction
i2c reset - re-init the I2C Controller
i2c speed [speed] - show or set I2C bus speed
```

### Probing for devices

Before you can probe for devices you have to select the bus

* 0 -> I2C1
* 1 -> I2C2
* 2 -> I2C3

Scanning for the PMIC
```
=> i2c dev 0
Setting bus to 0
=> i2c probe
Valid chip addresses: 08
```
Scanning for the *connected* Bricks

```
=> i2c dev 1
Setting bus to 1
=> i2c probe
Valid chip addresses: 00 48 60
```

## Accessing i2c from Linux

From Linux the latest Yocto builds based on meta-udoo do provide the i2c-tools in the ``udoo-image-full-cmdline``


Again probe for the PMIC (0x08), the 'UU' indicates there is a device but it is used by a driver.
```
root@udooneo:~# i2cdetect -y 0
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- UU -- -- -- -- -- -- -- 
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
70: -- -- -- -- -- -- -- -- 
```
Scanning for the bricks
```
i2cdetect -y 1
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
40: -- -- -- -- -- -- -- -- 48 -- -- -- -- -- -- -- 
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
60: UU -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
70: -- -- -- -- -- -- -- --                         
```
You may wonder why the temp sensor (0x48) is not used by the driver. This is because we have to enable the driver first:

```
sudo sh -c 'echo lm75 0x48 > /sys/class/i2c-dev/i2c-1/device/new_device'
[   64.008744] cfg80211: Verifying active interfaces after reg change
[   81.405664] i2c i2c-1: new_device: Instantiated device lm75 at 0x48
[   81.423154] lm75 1-0048: hwmon0: sensor 'lm75'
```
After this the temperature sensor is blocked by the driver

```
root@udooneo:~# i2cdetect -y  1
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
40: -- -- -- -- -- -- -- -- UU -- -- -- -- -- -- -- 
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
60: UU -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
70: -- -- -- -- -- -- -- --
```

# Raw Sensor access
You may want to directly talk to the sensors connected to the board and not through the driver layer. This can be achieved by balcklisting the drivers

```
root@udooneo:~# echo "blacklist lm75" > /etc/modprobe.d/blacklist-bricks.conf
root@udooneo:~# echo "blacklist mpl3115" >> /etc/modprobe.d/blacklist-bricks.conf
root@udooneo:~# echo "blacklist fxas2100x" >> /etc/modprobe.d/blacklist-bricks.conf
root@udooneo:~# echo "blacklist fxos8700" >> /etc/modprobe.d/blacklist-bricks.conf   
```
After a reboot the driver are not loaded anymore

```
root@udooneo:~# i2cdetect -y  3
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- 1e -- 
20: 20 -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
70: -- -- -- -- -- -- -- -- 

root@udooneo:~# i2cdetect -y  1
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
40: -- -- -- -- -- -- -- -- 48 -- -- -- -- -- -- -- 
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
60: 60 -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
70: -- -- -- -- -- -- -- -- 
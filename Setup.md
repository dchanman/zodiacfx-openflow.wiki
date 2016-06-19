# Setup

This setup assumes that you are using Ubuntu on your development machine.

## Zodiac FX Setup

### Connecting via Serial Port

Make sure some serial port program like `picocom` is installed.

Plug in the ZodiacFX to your USB port and connect to it via serial port:
```
sudo picocom -b 115200 /dev/ttyACM0
```

### Setting up Ethernet Networks

On the ZodiacFX, check your network configurations:

```
Zodiac_FX# config
Zodiac_FX# show config
-------------------------------------------------------------------------
Configuration
 Name: Zodiac_FX
...
 IP Address: 10.0.1.99
 Netmask: 255.255.255.0
 Gateway: 10.0.1.1
...
-------------------------------------------------------------------------
```

Set up your dev machine to get on the same network as the ZodiacFX. Go to **Edit Connections** in your network settings and set the following for your **Ethernet 1** connection:

Example settings:

Option | Value
---|---
IPv4 Settings: Method | Manual
IPv4 Settings: Address | 10.0.1.253
IPv4 Settings: Netmask | 255.255.255.0
IPv4 Settings: Gateway | 10.0.1.1

Click on **IPv4 Settings > Routes...** and check the box that says **Use this connection only for resources on its network**.

The ZodiacFX comes with two default VLANs: *Native* and *OpenFlow*. The *Native* VLAN is the VLAN you want to attach your dev machine to, since your dev machine will eventually be running an OpenFlow controller.

Check the port configurations for the ZodiacFX:

```
Zodiac_FX# show ports
Zodiac_FX# show ports

-------------------------------------------------------------------------

Port 1
 Status: DOWN
 VLAN type: OpenFlow
 VLAN ID: 100

Port 2
 Status: DOWN
 VLAN type: OpenFlow
 VLAN ID: 100

Port 3
 Status: DOWN
 VLAN type: OpenFlow
 VLAN ID: 100

Port 4
 Status: DOWN
 VLAN type: Native
 VLAN ID: 200

-------------------------------------------------------------------------
```

By default, ZodiacFX's port 4 is set to the Native VLAN and ports 1-3 are set to OpenFlow. Plug an ethernet cable from your dev machine into port 4.

You should now be able to ping the ZodiacFX from your dev machine:

```
Ubuntu$ ping 10.0.1.99
PING 10.0.1.99 (10.0.1.99) 56(84) bytes of data.
64 bytes from 10.0.1.99: icmp_seq=1 ttl=255 time=0.327 ms
...
```

## Ryu Setup

The quickstart from [Ryu](http://ryu.readthedocs.io/en/latest/getting_started.html) was helpful for quickstart:

```
pip install ryu
```

For now, no additional optional components were installed.

## Ryu Dumb L2 Switch Python Program

The [L2 Switch](http://ryu.readthedocs.io/en/latest/writing_ryu_app.html) should work right out of the box.
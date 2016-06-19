# Setup

## Zodiac FX Setup

### Connecting via Serial Port

Make sure some serial port program like `picocom` is installed.

Plug in the ZodiacFX to your USB port and connect to it via serial port:
```
sudo picocom -b 115200 /dev/ttyACM0
```

### Connecting your dev machine


## Ryu Setup

The quickstart from [Ryu](http://ryu.readthedocs.io/en/latest/getting_started.html) was helpful for quickstart:

```
pip install ryu
```

For now, no additional optional components were installed.

## Ryu Dumb L2 Switch Python Program

The [L2 Switch](http://ryu.readthedocs.io/en/latest/writing_ryu_app.html) should work right out of the box.
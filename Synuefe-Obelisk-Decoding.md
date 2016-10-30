# Synuefe Obelisk JSON

Please download the JSON from this project's github repository:
https://raw.githubusercontent.com/ixalon/elitedangerous/master/synuefe-obelisk/obelisk.json

* The JSON encodes 138 frames that make up a single loop
* Each frame has the boolean state of each of the 108 triangles (36 x 3), true for lit, false for unlit
* It includes 96 unique states (state=0 to 95)
* Each state may be displayed on 1 to 10 consecutive frames
  * The 2nd state (state=1) is displayed on the most frames (10)
* Once a state has been displayed, it is not shown again in the same loop

## JSON format

The JSON for each frame is as follows:

```javascript
{
  "frame":<frame-int>,
  "state":<state-int>,
  "hash":"<sha1-of-trangle-states>",
  "triangles":{
    "top":[<boolean>,<boolean>,<boolean>...x36],
    "middle": [<boolean>,<boolean>,<boolean>...x36],
    "bottom": [<boolean>,<boolean>,<boolean>...x36]
  }
}
```

The `triangle` arrays are ordered top-left to bottom-right, i.e. the indicies of the top/middle/bottom set of triangles are:
```
         0      1
       2          3
     6   4      5   7
  10   8          9   11
    14  12      13  15
  18  16          17  19
    22  20      21  23
  26  24          25  27
    30  28      29  31
      32          33
        34      35 
```

## Validation Images

The extracted data has been used to overlay the lit (red) and unlit (black) states over the original video frames. This can be used to validate that the data is correct.

These frames are available at:
https://github.com/ixalon/elitedangerous/tree/master/synuefe-obelisk/validation-images

## Credits
* Big thanks to [CMDR Ozric](https://forums.frontier.co.uk/member.php/8418-Ozric) for the video I processed to extract this information.
* CMDR xdeath for finding Synuefe xr-h d11-102, Planet 1 B so quickly
* Everyone else on the [Canonn thread](https://forums.frontier.co.uk/showthread.php/300054-Alien-archeology-and-other-mysteries-Thread-9-The-Canonn) for leaving no stone/artefact/relic/etc unturned/untraded/unshotat.
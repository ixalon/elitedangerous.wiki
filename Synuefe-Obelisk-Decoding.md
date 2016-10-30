# Synuefe Obelisk JSON

Please download the JSON from this project's github repository:
https://raw.githubusercontent.com/ixalon/elitedangerous/master/synuefe-obelisk/obelisk.json

* The source video was 13 seconds long at 60fps, from this 771 frames were extracted
* The JSON encodes 238 frames that make up a single loop
* 238 frames are almost exactly 4 seconds at 60fps.
* Each frame has the boolean state of each of the 108 triangles (36 x 3), true for lit, false for unlit
* It includes 96 unique states (state=0 to 95)
* Each state may be displayed on 1 to 10 consecutive frames (i.e. 1/60th to 1/6th of a second) 
  * The 2nd state (state=1) is displayed on the most frames (10)
* Once a state has been displayed, it is not shown again in the same loop
* The loop in the JSON begins at an arbitrary state (state=0) - it may not be the first state required to decode the message
* A HTML5 animated rendering of the sequence: https://ixalon.github.io/elitedangerous/
* Some basic frequency analysis: http://imgur.com/a/xnDBR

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

The `triangle` arrays are ordered top to bottom, inside to outside, left to right, i.e. the indicies of the top/middle/bottom set of triangles are:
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

This may appear a strange order, but it is the easiest to iterate over to calculate positions when rendering:

```javascript
var countPerRow = [1,1,2,2,2,2,2,2,2,1,1];
function coords(left, top, columnWidth, rowHeight, gap) {
        var output = [];
        for(var i in countPerRow) {
                var offset = i % 2;
                for(var x = 0; x < countPerRow[i] * 2; x+=2) {
                        output.push({x: left + (3 - (x + offset)) * columnWidth, y: top + i * rowHeight, pos: "left"});
                        output.push({x: gap + left + (columnWidth * 4) + (x + offset) * columnWidth, y: top + i * rowHeight, pos: "right"});
                }
        }
        return output;
}
```

## Validation Images

The extracted data has been used to overlay the lit (red) and unlit (black) states over the original video frames. This can be used to validate that the data is correct.

These frames are available at:
https://github.com/ixalon/elitedangerous/tree/master/synuefe-obelisk/validation-images

## Example

```javascript
{
	"frame": 0,
	"triangles": {
		"top": [false, true, true, false, true, true, true, false, false, true, false, true, true, false, false, false, true, false, false, false, false, true, true, false, false, true, false, true, false, true, true, false, true, true, true, false],
		"middle": [true, true, true, true, true, false, true, true, true, false, true, true, true, false, false, false, false, false, false, true, true, false, false, false, true, false, true, false, false, false, false, true, true, false, false, true],
		"bottom": [true, false, false, false, false, true, false, false, false, true, true, false, true, false, false, false, true, false, false, true, true, false, false, false, false, true, true, false, false, true, true, false, true, true, true, false]
	},
	"hash": "d76f2a3f09875e1e22f5139b1f40c62567569653",
	"state": 0
}
```
![Frame 0](https://raw.githubusercontent.com/ixalon/elitedangerous/master/synuefe-obelisk/validation-images/0000.png)

## Credits
* Big thanks to [CMDR Ozric](https://forums.frontier.co.uk/member.php/8418-Ozric) for the video I processed to extract this information.
* CMDR xdeath for finding Synuefe xr-h d11-102, Planet 1 B so quickly
* Everyone else on the [Canonn thread](https://forums.frontier.co.uk/showthread.php/300054-Alien-archeology-and-other-mysteries-Thread-9-The-Canonn) for leaving no stone/artefact/relic/etc unturned/untraded/unshotat.
* file -> example -> firmata -> standard firmata
* run node with johhny five module

## Led
```
var five = require('johhny-five');
var board = new five.Board();
var led = new five.Led(13);
board.on('ready', function() {
  led.blink(); //led.blink(1000)
})
```
* led.on()
* led.off()
* led.stop() //stop blinking
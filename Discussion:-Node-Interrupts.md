When the Node's button is pressed, moves or reaches the min/max temperature set it will trigger a interrupt change. You can set a callback on an interrupt change, but not use Serial in it - so no logging or LoRa communication. After the interrupt change callback runs, `loop()` will also run. So the interrupt change callback has to set a flag which the `loop()` will use to determine why it was run.

All this difficulties we'd like to hide from the user. Here are different proposals to do so:

# Proposal A

```c
#include <TheThingsNode.h>

TheThingsNode node;

void setup() {

	// must be called before calling any other node method
	node.setup();

	node.setInterval(true, 60000);
	node.onInterval(interval);

	node.setTemperatureAlert(true, 0, 30, 55);
	node.onTemperatureAlert(onTemperatureAlert);
}

// runs constantly unless device sleeps, which is the last thing that node.loop() does
// device can sleep for max of 8s but only when total sleeps is 60s (set via setInterval) will node.loop() run the onInterval callback
// device will also wake up on interrupt changes, which node.loop() will detect and call on* methods
void loop() {

	// should be the only thing in the loop
	// will 
	node.loop();
}

void interval() {
	// do something that needs to be done on an interval
}

void onTemperatureAlert() {
	// do something on temperature alert
}
```

# Proposal B

This variant removes the need to set callbacks with the above `on*()` methods. But the `loop()` code is a lot more extensive. It basically does what the above `node.loop()` did for you.

```c
#include <TheThingsNode.h>

TheThingsNode node;

void setup() {

	// must be called before calling any other node method
	node.setup();

	node.setInterval(true, 60000);
	node.setTemperatureAlert(true, 0, 30, 55);
}

// runs constantly unless device sleeps, which is the last thing that node.loop() does
// device can sleep for max of 8s but only when total sleeps is 60s (set via setInterval) will node.loop() run the onInterval callback
// device will also wake up on interrupt changes, which node.loop() will detect and call on* methods
void loop() {

	// must be called first thing for it to figure out why loop() ran
	node_reason reason = node.loop();

	switch (reason) {
		case INTERVAL:
			interval();
			break;
		case TEMPERATURE:
			onTemperatureAlert();
			break;
		// .. others
	}

	// must be called last thing in loop() to reset flags and put the node to sleep
	node.sleep();
}

void interval() {
	// do something that needs to be done on an interval
}

void onTemperatureAlert() {
	// do something on temperature alert
}
```
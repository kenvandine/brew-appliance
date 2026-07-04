## 5-Gallon All-Electric BIAB System Specification
Controller Platform: Raspberry Pi 4 B (Ubuntu)
Safety Profile: Fully enclosed, zero exposed high-voltage AC mains wiring
Architecture: Automated Single-Vessel Brew-in-a-Bag (BIAB) + Fermentation Logging
------------------------------
## 1. System Bill of Materials (Shopping List)## 1.1 Automation & Electrical Components

* Digital Loggers IoT Power Relay version 2
* Purpose: Safe, enclosed 120V relay unit. Takes low-voltage 3.3V/5V signals from the Pi to safely switch high-current heating elements. Features an internal optical isolator and a 12A circuit breaker.
* HiLetgo 3pcs DS18B20 Waterproof Temperature Sensors
* Purpose: Digital 1-wire temperature probes. They daisy-chain together onto a single pin array.
* Electronics-Salon Screw Terminal Block Breakout Board for Pi 4
* Purpose: Secure, industrial wire-clamping breakout card that mounts over the Pi's GPIO pins, eliminating loose terminal blocks.
* 1/4 Watt 4.7k Ohm Resistors (10-pack)
* Purpose: Used as a mandatory hardware data pull-up resistor across the 1-Wire data bus lines.
* Female-to-Female Jumper Wires Ribbon Cable
* Purpose: Safe, low-voltage control paths linking the Pi breakout pins to the IoT Relay signal inputs.

## 1.2 Hot-Side & Cold-Side Vessel Hardware

* TRUE Weldless 1.5" Tri-Clamp Bulkhead Flange
* Purpose: Creates a safe, commercial-grade sanitary seal on your 5-gallon metal kettle without requiring welding.
* [Derschutze 120V 1650W Weldless Tri-Clamp Heating Element](https://www.brewhardware.com/product_p/element1650_tc.htm)
* Purpose: Food-grade stainless ripple element inside a fully water-sealed plastic shroud shell. Employs a locking twist connector to prevent accidental plug displacement or open terminal shorts.
* [1.5" Tri-Clamp Gaskets and Wing-Nut Clamps](https://www.brewhardware.com/product_p/tc15clamp.htm)
* Purpose: Mechanically seals the heating element base assembly to your kettle's weldless bulkhead.
* Topsflo 12V DC Food-Grade Magnetic Beer Brewing Pump
* Purpose: Low-voltage wort pump. Prevents localized hot spots underneath the grains by cycling liquid across the thermowell probe.
* Brewers Hardware 12-Inch Stainless Steel Weldless Thermowell
* Purpose: Tight mechanical insertion pipe protecting your digital kettle sensor from hot boiling wort.
* Two-Hole Carboy Rubber Bung (Size #6.5 or #7)
* Purpose: Replaces standard carboy caps. Seats an active airlock in hole one and a thermal probe jacket in hole two.
* 12-Inch Straight Stainless Steel Fermentation Thermowell Tube
* Purpose: Plunges directly into your carboy core to log heat generated during primary yeast fermentation cycles.

## 1.3 Fabrication Tools

* QMax 1-5/8" (41mm) Sheet Metal Knockout Punch
* Purpose: Smoothly shears a perfectly round, distortion-free hole through stainless steel walls for the 1.5" bulkhead.
* Tungsten Carbide Tipped 1-5/8" Hole Saw Bit
* Purpose: Used alongside standard power drills to open the starter guide path needed by the knockout punch bolt.
* Deburring Tool for Metal Edges
* Purpose: Scrapes raw edges clean to protect the integrity of silicone compression washers.

------------------------------
## 2. Hardware Assembly Blueprint## Step 1: Kettle Machining & Porting

   1. Measure and mark your kettle wall 2.5 to 3 inches above its internal floor base line. Ensure your element will mount high enough to clear the bottom corner curves of your pot but low enough to stay submerged under water during the mash.
   2. Put on safety glasses. Chuck the 1-5/8" Tungsten Carbide Hole Saw into a hand drill. Apply a drop of lubricating cutting fluid or dish soap to the mark, and run the drill at slow speed to create a clean pilot hole.
   3. Disassemble your QMax 41mm Knockout Punch. Feed the center tension bolt through the pilot hole from the outside. Screw the split cutting die onto the thread on the interior wall face.
   4. Tighten the hex bolt with a wrench. The die will compress and cleanly punch out a round 41mm hole.
   5. Use the Deburring Tool to scrape away sharp steel burrs along both sides of the opening until it is perfectly smooth.

## Step 2: Kettle Fitting Installations

   1. Fit the silicone washer onto your TRUE Weldless 1.5" Tri-Clamp Bulkhead. Push its thread out through the 41mm opening from the kettle's interior.
   2. Tighten the locknut onto the exterior threads using a wrench until the silicone ring compresses flat against the inner kettle wall.
   3. Sandwich a 1.5" Tri-Clamp gasket between your new bulkhead face and the Derschutze Enclosed Heating Element. Secure the assembly using the metal wing-nut clamp.
   4. Drill an additional 1/2" hole higher up on the kettle wall. Mount the 12-Inch Weldless Thermowell through it, tightening its hex locknuts firmly to secure a liquid-tight seal.

## Step 3: Low-Voltage Automation Control Wiring

   1. Press the Electronics-Salon Screw Terminal Breakout Board squarely onto your Pi 4's 40-pin GPIO pin array.
   2. Strip back the wire jacket leads of your two DS18B20 Temperature Probes. They use three colored lines: Red (Power), Black (Ground), and Yellow (1-Wire Data).
   3. Bridge a 4.7k Ohm Resistor directly across the 3.3V terminal and GPIO Pin 4 on your breakout board to function as a hardware data pull-up resistor.
   4. Twist the two Red wire lines together and clamp them down into the 3.3V terminal. Connect both Black lines into a GND terminal. Connect both Yellow Data lines into GPIO Pin 4.
   5. Connect a female-to-female jumper wire from GPIO Pin 17 on the breakout board to the positive (+) Control Input on the Digital Loggers IoT Power Relay.
   6. Connect a second jumper wire from any GND terminal on the breakout board to the negative (-) Control Input on the relay.
   7. Slide probe one into your kettle's thermowell. Pass probe two into your fermentation thermowell, and seat it inside your glass carboy using the two-hole rubber bung.

[ Raspberry Pi 4 Breakout ]
   ├── Terminal 3.3V  ──────┬─────── Sensors Red Line (VCC)
   │                        │
   │                     [4.7kΩ] (Data Bus Pull-up Resistor)
   │                        │
   ├── Terminal GPIO 4 ─────┴─────── Sensors Yellow Line (Data)
   ├── Terminal GND   ────────────── Sensors Black Line (GND)
   │
   ├── Terminal GPIO 17 ───────────> IoT Power Relay (+) Control Input
   └── Terminal GND   ─────────────> IoT Power Relay (-) Control Input

------------------------------
## 3. Ubuntu Linux System Environment Prep
Execute these commands in an open terminal on your Ubuntu-powered Pi 4 to configure the low-level hardware communication ports.

# Update local software repositories
sudo apt update && sudo apt upgrade -y
# Access the hardware kernel configuration boot settings
sudo nano /boot/firmware/config.txt

Scroll to the absolute bottom of the file and paste this hardware bus instruction layout string:

dtoverlay=w1-gpio

Press CTRL+O, then Enter to write out the data modifications. Press CTRL+X to exit.

# Reboot the kernel to initialize the new 1-Wire communication layer
sudo reboot

Once your system completes its restart cycle, verify that Ubuntu can natively read the electronic serial signatures of your temperature sensors:

ls /sys/bus/w1/devices/

The terminal should return two directories prefixed by 28- (for example: 28-00000abc123x and 28-00000def456y). These represent your physical kettle and carboy probes.
------------------------------
## 4. Node-RED Core Core Installation & Automation Stack## Step 1: Install Node-RED Engine
Deploy the visual Node-RED development interface via Ubuntu's built-in packaging tool:

sudo snap install node-red

Start the application background workspace daemon:

node-red

Open a browser window on any device on your local home network and navigate to: http://<YOUR_RASPBERRY_PI_IP_ADDRESS>:1880.
## Step 2: Install UI & Mathematical Automation Drivers

   1. Click the top-right menu lines inside the Node-RED web window and select Manage Palette.
   2. Click the Install tab.
   3. Search for and install node-red-dashboard (generates web-accessible gauges, charts, and control sliders).
   4. Search for and install node-red-contrib-pid (the Proportional-Integral-Derivative logic engine that calculates smooth temperature curves and eliminates overshoots).

## Step 3: Graphical Node Logic Wiring Schema
Arrange and connect your canvas components to match this automation logic framework:

[ UI Numeric Target Input ] ──> (set_temp) ───┐
                                              ▼
[ File In (Reads Kettle /sys file) ] ──> [ PID Calc Engine ] ──> [ PWM Function Splitter ] ──> [ GPIO Out 17 ] ──> Physical Relay
                                              ▲                                            └──> [ UI Text Dashboard Output ]
[ UI Button (Start Step Timer) ] ─────────────┘
                                              
[ File In (Reads Carboy /sys file) ] ─────────────────────────> [ UI Historical Line Chart ]

## Step 4: System Integration Automation Code
Drag a new Function Node onto the canvas, place it between your PID calculations node and your physical GPIO 17 output node, and paste this control block to drive the element cycles and step timer countdowns:

// PERSISTENT DATA LAYER STORAGE FOR BREW CYCLE STATE TRACKING
context.targetTemp = context.targetTemp || 0;
context.timerRemaining = context.timerRemaining || 0;
context.timerActive = context.timerActive || false;
// 1. Capture Dashboard Parameter Inputsif (msg.topic === "set_temp") {
    context.targetTemp = msg.payload;
}if (msg.topic === "start_timer") {
    context.timerRemaining = msg.payload * 60; // Convert minutes into raw tracking seconds
    context.timerActive = true;
}
// 2. Active Step Clock Logic Loop (Triggered by a 1-second system clock injection)if (context.timerActive && msg.topic === "clock_tick") {
    if (context.timerRemaining > 0) {
        context.timerRemaining--;
    } else {
        context.timerActive = false;
        context.targetTemp = 0; // Drop target temp to zero immediately when mash step finishes
        node.send([null, { payload: "BREW CYCLE COMPLETE - Kettle Power Cut" }]);
    }
}
// 3. Pulse Width Modulation (PWM) Solid State Logic Relay Modulation// Converts 0-100% PID math adjustments into a standard on/off timing sequenceif (msg.topic === "pid_power") {
    let outputPowerPercentage = msg.payload; 
    let currentTimeCycleSecond = new Date().getSeconds() % 10; // 10-second duty loop window
    
    if (currentTimeCycleSecond < (outputPowerPercentage / 10)) {
        msg.payload = 1; // High signal: Energize the heating element
    } else {
        msg.payload = 0; // Low signal: Cut power to the heating element
    }
    
    // Wire Out-1 path to your physical GPIO 17 Node. Wire Out-2 path to Dashboard Text outputs.
    node.send([msg, { payload: "Power Level: " + outputPowerPercentage + "% | Time Left: " + context.timerRemaining + "s" }]);
}

## Step 5: Final Deployment
Click the red Deploy button in the top right corner of Node-RED to push the automation live. Access your interactive control dashboard at any time by navigating to http://<YOUR_RASPBERRY_PI_IP_ADDRESS>:1880/ui.
------------------------------

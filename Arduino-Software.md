The stepper drivers are controlled by a [Teensy 3.2](https://www.pjrc.com/store/teensy32.html) which is a small ARM based controller.  Being 32 bit it provides a reasonable amount of memory and has embedded peripherals including USB and the normal digital input / output.

Programming the Teensy is by means of the Arduino environment (see [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software) in conjunction with the Teensyduino config/libraries that are specific to the Teensy series of controllers.   Teensyduino can be downloaded from: [https://www.pjrc.com/teensy/teensyduino.html](https://www.pjrc.com/teensy/teensyduino.html).  It's worth checking the version of Arduino that's supported by Teensyduino as it's sometimes a minor release behind.

All the Arduino code is in the Arduino/cutter folder (there are some other test Arduino projects in other folders).  As per normal Arduino practice, cutter.ino is the main program and there are a number of supporting .cpp and .h files.   There are a few things that can be "tweaked":

In cutter.ino the line `tickTimer.begin(timerTick, 400); ` sets the time between stepper pulses at full speed. The time is in microseconds (which equates to a 2.5kHz pulse rate).  Set this too small and your steppers will start to miss steps.  Too big and it's just slower than need be.

In hardware .cpp there a definitions of the pins to use for limit switches (x4),  direction and pulse outputs to the stepper drivers, an enable output for all the motors and a relay output to switch the wire current on and off.

It is possible to change the sense of the direction pins if a motor runs backwards e.g. 
` digitalWrite(DIRN_YR, ((value & 0x10) != 0) ? LOW : HIGH); // swapped pending a bit of rewiring.`


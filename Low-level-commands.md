# Stepper Controller

The stepper controller accepts the following commands:
* ? - show this message
* P - ping, show queue state
* A - abort now and clear queues
* Z - Abort current operation and clear queues
* S - Single step - DB where D is 4 bits of direction, P are pulse bits (1 to pulse), both hex digits
* L - Line in 4 dimensions SSSSSSSSAAAAAAAABBBBBBBBCCCCCCCCDDDDDDDD where S gives total number of steps and A-D are axes. All in hex, 2s complement
* H - Drives the steppers to their home positions
* E - Enable motors
* D - Disable motors
* W - Turn on hot wire
* X - Turn off hot wire

After each command it returns a 4 byte status:
* Y or N which says if the command was interpreted correctly (Y) or not (N).
* F or - has F if the command queue is full.
* E or - has E if the command queue is empty.
* a hex digit that encodes the status of all 4 limit switches.
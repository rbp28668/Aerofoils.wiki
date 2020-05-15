# Stepper Controller

The stepper controller accepts the commands shown below.  Each command is a single character but may be followed by parameters:
* ? - show this message
* P - ping, show queue state
* A - abort now and clear queues
* Z - Abort current operation and clear queues
* S - Single step - DP where D is 4 bits of direction, P are pulse bits (1 to pulse), both hex digits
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

The controller is designed to be very tolerant of intermittent slowdowns of the host PC with 2 levels of buffering - a command buffer and a smaller FIFO for stepper pulse and direction information.  The controller has quite a large command buffer and will queue commands. The smaller FIFO buffer  queues stepper pulse and direction information (4 bits of each).  This FIFO is emptied by an interrupt driven timer tick so that stepper pulses are produced with accurate timing.  Each time through the main loop if FIFO isn't full, any current operation (such as drawing a line) is "stepped".  If then the current operation has finished processing the next command is run.  A command may produce a new operation and so it continues until the command buffer is empty.


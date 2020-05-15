The cutter implements a G-Code interpreter.  It is compatible with code generated for Mach3 by other wing cutting programs such as Jedicut etc. 

# Implemented Commands
Note that axes for wing cutter are X,Y (left hand side, horizontal and vertical respectively) and U,V (right hand side).  A,Z can be used as aliases for U and V respectively.

## G Commands
* G00 - straight line as fast as possible (interpolated)
* G01 - straight line at given or active feed rate.
* G04 - dwell/pause for given time (P mS or S seconds)
* G17 - plane XY:  accepted but ignored.
* G20 - program coordinates are in inches
* G21 - program coordinates are in mm
* G28 - return to home position
* G38 - mirror imaging “on”
* G39 - mirror imaging “off”
* G40 - set cutter compensation off: accepted but ignored
* G49 - clear existing toolset offset: accepted but ignored
* G52 - set local workshift (offsets)
* G53 - cancel local workshift
* G90 - Absolute programming
* G91 - Incremental programming
* G94 - Feed rate is units (mm or inch) per minute.

## Machine Commands
* M00 - program stop (restartable)
* M01 - optional program stop (restartable)
* M02 - end of program
* M03 - wire on
* M05 - wire off
* M17 - Enable/Power all stepper motors
* M18 - Disable all stepper motors
* M30 - End program and reset to beginning

## Parameters
* F - feedrate (defaults to mm per sec)
* X - Left X position
* Y - Left Y position
* U - Right X position
* V - Right Y position
* A - Alternative Right X Position
* Z - Alternative Right Y Position
* N - line number
* P - dwell time in mS
* S - dwell time in S

## Structure of g code
For example, say a code begins with a linear rapid move at X1 Y1 (G00 X1 Y1). If the next function is another linear rapid move, it is not necessary to write G00 again. All that is needed on the next line of code is the new position (say, X2 Y2) because the modal condition is the same. Then, to change the function to a linear feed (G01), programming G01 on the following line would deactivate the linear rapid move and activate the linear feed.
Line numbers (N) are entirely optional.

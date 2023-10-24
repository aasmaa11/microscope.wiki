Microscope is a Python package that allows the control of different devices used in a Microscope. This Wiki will focus on describing the ASI stage handler and providing a step-by-step procedure to run the handler with Microscope-Cockpit. It will also sum-up all the tests that were done to check if the handler works as expected.

## Structure of Microscope


## ASI stage handler
As shown in the figure below, the ASI stage handler needs three classes: the ASIStage class, the ASIStageAxis class and the SerialConnection class. 

### ASIStage class
The ASIStage class needs as inputs names of each axis, names of lead screw associated with each axis, ... Inside the initialization function, the class instantiate an ASIStageAxis object (see ASIStageAxis section below) for each axis name passed as input. It also instantiate a serial connection with the input port to be able to send formatted serial commands to the stage (see SerialConnection section below).
#### List of functions
* **__init__:**
* **_do_disable:**
* **_do_enable:**
* **_do_shutdown:**
* **get_pwm_intensity:**
* **set_pwm_intensity:** 
* **set_pwm_state:**
* **axes:** Returns a dictionary that maps axis name to the corresponding instance of ASIStageAxis
* **position:** Returns a dictionary that maps axis name to their current position
* **limits:** Returns a dictionary that maps axis name to their limits
* **move_by:** Moves each axis to the relative position taken as input
* **move_to:** Moves each axis to the absolute position taken as input

### ASIStageAxis
#### List of functions
### SerialConnection
#### List of functions
* **__init__**: Constructs a serial connection using Python's serial module
* **_send**: Encodes the input command (see ASIStageAxis for examples of formatted commands), writes it to the serial connection and returns the decoded response

Following functions need to be modified or maybe moved to the ASIStage class because they refer to the axes
* **_set_ttl_in_mode**: Sets the TTL mode of the x-axis to the mode passed as input
* **_get_ttl_in_mode**: Getter for the TTL mode of the x-axis
* **_set_ttl_out_mode**: Sets the TTL mode of the y-axis to the mode passed as input
* **_get_ttl_out_mode**: Getter for the TTL mode of the y-axis

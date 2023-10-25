Below are the prerequisites to be able to run the ASI stage handler through Microscope-Cockpit and a step-by-step procedure to control the handler through Cockpit's user interface.

## Prerequisites
* Install the [VCP driver](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads). Windows user should download the CP210x Windows Drivers v6.7. With this driver, your computer will be able to recognize the ASI stage through the USB connection.
* Download [Python 3.9](https://www.python.org/downloads/release/python-390/). Once you installed Python, open the terminal and check if you have the correct version with `python –version`).
* Install the Python package Microscope-Cockpit by following this documentation: https://microscope-cockpit.org/install.

## Running the ASIStage class as a device server
Cockpit can recognize Microscope's device handlers when they run as device servers. A Microscope handler can run as a device server in two steps. Here are the steps for the ASIStage class.
1. Create a new Python file that instantiates the ASIStage class as a device server with the following lines of code:

        from microscope.device_server import device
        from microscope.simulators import SimulatedCamera
        
        DEVICES = [ device(SimulatedCamera, host="127.0.0.1", port=8000) ]
In the example above, the ASIStage class will run as a remote device at host 127.0.0.1 and port 8000.
2. Run the Python file created above with the following command in the terminal

`python -m microscope.device_server PATH-TO-CONFIGURATION-FILE `

## Connect to a device server
To check if your handler runs as a device server, one can instantiate remote devices with Pyro using name of the class handler as well as the host and port of the remote device. Below is an example with the ASIStage class.

        import Pyro4

        asiStageInstance = Pyro4.Proxy('PYRO:SomeLaser@127.0.0.1:8000')
        asiStageInstance._move_to(....)

The asiStageInstance can then be used as an instance of the ASIStage class to perform changes on the stage. 

## Running Cockpit with a depot file
To know the host and port on which the device server is running, a depot file must be passed to Cockpit. Below is an example of a depot file for an ASI stage handler that is running at the host ... and at the port ....

    type: cockpit.devices.microscopeDevice.ASIStage
    uri: PYRO:stage@localhost:8000
    x-axis-name: x
    y-axis-name: y
    x-units-per-micron: 1
    y-units-per-micron: 1

Once the depot file is created, it must be passed to Cockpit using the following command.
    
    cockpit --depot-file DEPOT-CONFIG-PATH
Controller configuration is by default centralized, so every controller in the mesh, must honor the configuration the server has for itself.

On Startup, the controller needs to send a MQTT message to it's default server (that one is defined at compile time and it is on include\wifi_config.h)
The server will send a response with the parameter's that the server has for that controller, based on the MacAddress of the device.
Every configuration parameter can be altered by the server and has to be honored by the controller.
Every device is identified by its Mac Address, and can have a device Name.





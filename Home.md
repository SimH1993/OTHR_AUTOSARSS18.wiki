Welcome to the OTHR_AUTOSARSS18 wiki!

# Overleaf Dokumentation

https://www.overleaf.com/17616243zjdfxnkbzywn

# Needed Ports
* Trigger Ports
* Server/Client Ports
* Sender/Receiver Ports

# Needed Classes

## SWC
* abstract BaseClass
* abstract Port
* SWC
* Runnable
* TriggerPort
* ServerClientPort
* SenderReceiverPort
* interface HandlerInterface


## BSW
* abstract ActuatorSensor(Port)
* TasterHandler
* Taster //ActuatorSensor, in TasterHandler
* MotorHandler
* Motor //ActuatorSensor, in MotorHandler
* UltraschallHandler
* Ultraschall //ActuatorSensor, in UltraschallHandler
* JoystickHandler
* interface DIOInterface
* //internDIO // ActuatorSensor, in DIOInterface
* //externDIO(address) //in DIOInterface
* interface ADCInterface
* //internADC //ActuatorSensor, in ADCInterface
* //externADC(address) //in ADCInterface
* I2CHandler //ActuatorSensor
* DisplayHandler
* LEDHandler
* LEDPort(address, indx) //in LEDHandler
* CommunicatonManager(bt_address, master/slave)
* SoundHandler
* Brick/OSEKSystem


## OSEK
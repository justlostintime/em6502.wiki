Developing Emulator Devices

Developing Drivers for the em6502 emulator is supported by the IDE through the Device management→Develop  and test Menu selection.

![image](https://user-images.githubusercontent.com/2708327/185807080-85853c18-b1d2-441f-ad10-045b0fbc66cc.png)
o start a new Device click new. You will be provided with a new device Template.
For the CT6502Mon default Computer definition.

    1. 0000-00FF Zero Page
    2. 0100-01FF Stack Page
    3. 0200-DFFF Available Ram Memory
    4. E000-EFFF Reserved for IO Devices
    5. F000-FFFF  Rom monitor CT6502
    6. 
For this configuration devices should be developed for this range. But the devices are not required to do this. Device address are provided by the computer configuration information.

Device supported Events.
The device can raise a number of different events to the cpu.
Or receive a number of events from the CPU.
Looking at the Device Template can be seen the events that can be raised by a device.
```
'
' Fast unsafe can be define to improve the performance after the device has been debugged
' Specifying this will cause the code to be translated to c code and then compiled
'
fast unsafe

' These are the possible interruptsevents the device may raise to the cpu
' Example usage:
' if Button Press then Raise IRQ()
'
Event RESET()		        ' Indicate a reset to the cpu
Event IRQ()			' Indicate an IRQ to cpu
Event NMI()			' Indicate an NMI to cpu
Event Halt()			' Halt and terminate the cpu/computer session 

' These are the memory constraints this device will occupy in the 6502 memory map
'
Public MemoryStart As Long = 0                    ' Start of this block of memory
Public MemoryEnd As Long = 0                      ' End of valid memory
Public MemoryLen As Long = 0                      ' Length of this memory block

' If required a direct link to the CPU is provided if this property is defined.
' It is set by the Computer during the definition of the configuration.
'
Property TheCpu as Variant use $TheCpu

' In the Default configuration IO devices should map 16 bytes of memory standard.

' Define an actual memory block, only needed if you device emulates some type of memory
Public Mem As New Byte[100]                              ' The actual memory

'These are required and provided by you .. see _new()
Property Read Name As String Use $Name		' Every device gets a name

'This is expected to contain the text parameter list passed to your device
'during configuration
Property Read Parameters As String Use $Parameters  ' coma separated list of all loaded binaries

'The emulator will pass the following information when your device is loaded
' Start    This is the start location your device will occupy
' Length   This is the number of memory mapped bytes required by your device
' UserDefinedParameters - This is any configuration information your device requires at startup
Public Sub _New(Start As Long, Length As Long, UserDefinedParameters As String)

  MemoryStart = Start
  MemoryEnd = start + Length - 1
  MemoryLen = Length
  Mem = New Byte[Length]                ' this is an example of needing memory, see the TTYSIM for ther example
  $Name = "Widgit"                      ' this may be anything you like, but should be unique to your device
  $Parameters = UserDefinedParameters   ' save the config parameters
  'Debug $Name;;"Defined at : $"; Hex(Start, 6);"-$";Hex(MemoryEnd,6); " For length("; length; ")$"; Hex(length)

End

' the get is used by the emulator to request a byte from your device
' this is an example of ram interface
' The emulator validates the address for your device before it is called
'
Public Sub _get(memoryAddress As Long) As Byte

  Return Mem[memoryAddress - MemoryStart]

End

' This is called by the emulator to pass a byte to your device
' This is an example of simple memory
'
Public Sub _put(value As Byte, memoryAddress As Long)
  'Debug "Store to "; hex(MemoryAddress,6) ;; "Value = ";Hex(value,2);; "Read = ";
  Mem[memoryAddress - MemoryStart] = value
  'Debug hex(Mem[memoryAddress - MemoryStart],2)
End

' The halt Public function will be called by the CPU if it is halted
' Or shutdown. This is optional
Public sub halt()
  
   error "My Widgit Halted"
  
end

' This is required, and does not need to be changed
' It validates the address before reads or writes
' Not used in most cases during emulation
' the emulator validates early
'
Public Sub _InRange(Address As Long) As Boolean

  If Address >= MemoryStart And If Address <= MemoryEnd Then
      Return True
  Endif
  Return False

End
```
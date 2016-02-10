# HARDSPLOIT API DOCUMENTATION
* GENERAL INFORMATION
    * [API USE EXAMPLE](#api-use-example)


* VERSION

    * [GET HARDSPLOIT API VERSION](#get-hardsploit-api-version)
    * [GET HARDWARE & SOFTWARE VERSION OF THE BOARD](#get-hardware-software-version-of-the-board)

* FIRMWARE
    * [UPLOAD FIRMWARE IN FPGA](#upload-firmware-in-fpga)

* HELPING WIRING
  * [SIGNAL HELPING WIRING](#signal-helping-wiring)
  * [SET CUSTOM VALUE WIRING LED](#set-custom-value-wiring-led)

* PARALLEL MEMORY
    * [Read parallel memory without multiplexing](#read-parallel-memory-without-multiplexing)

* SPI MODULE
    * [SPI INTERACT](#spi-interact)
    * [SPI generic dump](#spi-generic-dump)
    * [SPI generic import](#spi-generic-import)


* I2C MODULE
    * [I2C SCAN](#i2c-scan)
    * [I2C INTERACT](#i2c-interact)
    * [I2C generic dump](#i2c-generic-dump)
    * [I2C generic import](#i2c-generic-import)


* TEST MODULE
    * [TEST INTERACT WRITE](#test-interact-write)
    * [TEST INTERACT READ](#test-interact-read)




## API USE EXAMPLE
```ruby
#!/usr/bin/ruby
require_relative 'HardsploitAPI/HardsploitAPI'

def callbackInfo(receiveData)
	print receiveData  + "\n"
end

def callbackError(receiveData)
	print receiveData  + "\n"
end

def callbackData(receiveData)
	puts "received #{receiveData.size}"
	p receiveData
end

def callbackSpeedOfTransfert(receiveData)
	puts receiveData  
end

def check_SendAndReceivedData(value)
	case value
		when HardsploitAPI::USB_STATE::PACKET_IS_TOO_LARGE
			puts "PACKET_IS_TOO_LARGE max: #{HardsploitAPI::USB::USB_TRAME_SIZE}"
		when HardsploitAPI::USB_STATE::ERROR_SEND
			puts "ERROR_SEND\n"
		when HardsploitAPI::USB_STATE::BUSY
			puts "BUSY"
		when HardsploitAPI::USB_STATE::TIMEOUT_RECEIVE
			puts "TIMEOUT_RECEIVE\n"
		else
			p value
	end
end


def check_ReceivedData
	result = HardAPI.receiveDATA(2000)
	case result
		when HardsploitAPI::USB_STATE::BUSY
			puts "BUSY"
		when HardsploitAPI::USB_STATE::TIMEOUT_RECEIVE
			puts "TIMEOUT_RECEIVE\n"
		else
			puts "Received"
			p result
	end
end

def check_SendData( value)
	case value
		when HardsploitAPI::USB_STATE::SUCCESSFUL_SEND
			puts "SUCCESSFUL_SEND"
		when HardsploitAPI::USB_STATE::PACKET_IS_TOO_LARGE
			puts "PACKET_IS_TOO_LARGE max: #{USB::USB_TRAME_SIZE}"
		when HardsploitAPI::USB_STATE::ERROR_SEND
			puts "ERROR_SEND\n"
		else
			puts "UNKNOWN SEND STATE"
	end
end

HardAPI = HardsploitAPI.new(method(:callbackData),method(:callbackInfo),method(:callbackError),method(:callbackSpeedOfTransfert))

case HardAPI.connect
	when HardsploitAPI::USB_STATE::NOT_CONNECTED
		puts "Hardsploit not found"
	when HardsploitAPI::USB_STATE::UNKNOWN_CONNECTED
		puts "Hardsploit not found  maybe BUSY or a device with the same IdVendor and IdProduct was found"
	when HardsploitAPI::USB_STATE::CONNECTED
		puts "Hardsploit found #{HardAPI.device_version}\n"

	else
		puts "UNKNOWN STATE OF HARDSPLOIT"
end



```
## GET HARDSPLOIT API VERSION
```ruby
		puts "API VERSION : #{HardsploitAPI::VERSION::API}"
```

## GET HARDWARE & SOFTWARE VERSION OF THE BOARD
```ruby
  puts "HARDWARE & SOFTWARE VERSION OF THE BOARD : #{HardAPI.getVersionNumber}"
```


## UPLOAD FIRMWARE IN FPGA
USAGE

```ruby
	print "Upload Firmware  check : #{HardAPI.uploadFirmware(pathFirmware: "Hardsploit_NO_MUX_PARALLELE_MEMORY.rpd",checkFirmware: false)}"
```

| Parametter         |     Type    |           Range                          |
| :-----------------:| :---------: | :--------------------------------------: |
| pathFirmware       |    string   | file path of a module FPGA (rpd file)    |
| checkFirmware      |    boolean  | true = check , false no check            |

When checkFirmware is false

    return always true

When checkFirmware is true

    return true if firmware write = firmware read (slow because read the firmware for check)


## SIGNAL HELPING WIRING
#### AVAILABLE HELPING

|       Module           |  Signals available                          |
| :---------------------:| :-----------------------------------------: |
| No mux parallele       |    A0-A31  D0-D15 RST CE OE WE CLK WP ADV   |
| SPI                    |    CS SPI_CLK MOSI MISO                     |
| I2C                    |    I2C_CLK SDA MOSI MISO                    |


#### USAGE
```ruby
HardAPI.signalHelpingWiring(signal: "A0")
HardAPI.signalHelpingWiring(signal: "A1")
HardAPI.signalHelpingWiring(signal: "A2")
...
HardAPI.signalHelpingWiring(signal: "A31")

HardAPI.signalHelpingWiring(signal: "D0")
...
HardAPI.signalHelpingWiring(signal: "D15")

HardAPI.signalHelpingWiring(signal: "MOSI")

```

## SET CUSTOM VALUE WIRING LED

#### USAGE
```ruby
#setWiringLeds (PortH PortG PortF PortE PortD PortC PortB PortA)
HardAPI.setWiringLeds(0xFF00FF00FF00FF00)
```
All LEDs on each port are :

    A OFF
    B ON
    C OFF
    D ON
    E OFF
    F ON
    G OFF
    H ON



## I2C SCAN

### i2c_Scan

| Parametter       |   Type              |           Range                          |
| :---------------:| :-----------------: | :--------------------------------------------------------------------------------------: |
| speed            | HardsploitAPI::I2C  | HardsploitAPI::I2C::KHZ_100 HardsploitAPI::I2C::KHZ_400 HardsploitAPI::I2C::KHZ_1000     |

Return an array with 256 items

#### SIGNAL
    I2C_CLK -> A0
    SDA -> A1

#### USAGE
```ruby
#Scan at 100 Khz
scan = HardAPI.I2c_Scan(HardAPI::I2C::KHZ_100)

#OR

#Scan at 400 Khz
scan = HardAPI.I2c_Scan(HardAPI::I2C::KHZ_400)

#OR

#Scan at 1000 Khz
scan = HardAPI.I2c_Scan(HardAPI::I2C::KHZ_1000)

#check parity of array index to know if a Read or Write address
# Index 0 is write address because is is even
# Index 1 is read address because it is  odd

# Index 160 (0xA0) is write address because is is even
# Index 161 (0xA1) is read address because is is odd

#If value is 0 slave address is not available
#If valude is 1 slave address is available
for i in (0..scan.size-1) do
  puts " #{(i).to_s(16)} #{scan[i]}"
end

```


Each index is the address
If 0 = NACK
If 1 = ACK

    Index
    0       ->0 (NACK)
    1       ->0 (NACK)
    ...
    160(A0) -> 1(ACK)
    161(A1) -> 1(ACK)
    ...
    254(FE) -> 0(NACK)
    255(FF) -> 0(NACK)
Here, there are only 2 addresses available A0(Write address) and A1(read address)

## I2C INTERACT

#### i2c_Interact

| Parametter       |   Type              |           Range                          |
| :---------------:| :-----------------: | :--------------------------------------------------------------------------------------: |
| speed            | HardsploitAPI::I2C  | HardsploitAPI::I2C::KHZ_100 HardsploitAPI::I2C::KHZ_400 HardsploitAPI::I2C::KHZ_1000     |
| payload          |  array  byte        |  <= 4000                                                                                 |

Buffer size for send = 4000 bytes

Receive buffer 2 times more bytes than sent

#### SIGNAL
    I2C_CLK -> A0
    SDA -> A1

#### USAGE
```ruby
#HardsploitAPI::I2C::KHZ_100
#HardsploitAPI::I2C::KHZ_400
#HardsploitAPI::I2C::KHZ_1000

#SizeH SizeL address(read or write) dataN

testpack = Array.new
#We want to write 2 bytes


#Write 4 bytes at 0x00 0x00
payload.push HardsploitAPI.lowByte(4)  #Count Low  Byte
payload.push HardsploitAPI.highByte(4)   #Count High Byte
payload.push 0xA0 #I2C write address
payload.push 41  #First data byte  A
payload.push 42  #Second data byte B
payload.push 43  #Third data byte  C
payload.push 44  #Fourth data byte D

#Write pointer of I2C memory (64K)  (base address A0) at 0x00 0x00
payload.push HardsploitAPI.lowByte(2)  #Count Low  Byte
payload.push HardsploitAPI.highByte(2)   #Count High Byte
payload.push 0xA0 #I2C write address
payload.push 0x00 #Hight byte where you want write in the memory
payload.push 0x00 #Low byte where you want write in the memory

#read 4 bytes
payload.push HardsploitAPI.lowByte(4)  #Count Low  Byte
payload.push HardsploitAPI.highByte(4)   #Count High Byte
payload.push 0xA1 #Read address


HardAPI.i2c_Interact(speed: HardsploitAPI::I2C::KHZ_100,payload: payload)

```

Type of command for I2C

    SizePayloadMinus3H SizePayloadMinus3L I2Caddress(read or write) dataN

If you want to send 2 bytes(0x21 0x22)  at 0xA0 address  

    0x00 0x02 0xA0 0x21 0x22

To read 10 bytes at 0xA1 address

    0x00 0x0A 0xA1

Answer of command :

    (0000000 ACK_ERROR  R/W)  (DATA)

Answer Read with ACK

    0b00000001 DATA

Answer Read with NACK

    0b00000011 DATA (data are probably wrong because we don’t have the answer of slave)

Answer Write with ACK

    0b00000000 0b0000000

Answer Write with NACK

    0b00000010 0b0000000



## I2C GENERIC DUMP

```ruby
HardAPI.i2c_Generic_Dump (speed: HardsploitAPI::I2C::KHZ_100,i2cBaseAddress: 0xA0,startAddress: 0,stopAddress: 1000,sizeMax:8192 )
```

Tips: Number of byte for address is calculatated by sizeMax

Receive data in callback data for each packet and can be stored in database, file etc for large memory is useful.


| Parametter       |   Type   |           Range                          |
| :---------------:| :------: | :--------------------------------------: |
| speed            | integer  | 0 to 2 (100khz 400Khz 1Mhz)              |
| i2cBaseAddress   |   byte   | 0 to 255 (write address = base address)  |
| startAddress     | integer  | 0 to sizeMax-1                           |
| stopAddress      | integer  | 0 to sizeMax-1                           |
| sizeMax          | integer  | 2^32  about 4giga                        |



## I2C GENERIC IMPORT

```ruby
#I2C EEPROM example
HardAPI.i2c_Generic_Import(speed:HardsploitAPI::I2C::KHZ_100,i2cBaseAddress:0xA0,startAddress:0x00,pageSize:32,memorySize:64000,dataFile:"EEPROM.bin",writePageLatency:0.003)
```
| Parametter       |   Type   |           Range                          |
| :---------------:| :------: | :--------------------------------------: |
| speed            | integer  | 0 to 2 (100khz 400Khz 1Mhz)              |
| i2cBaseAddress   |   byte   | 0 to 255 (write address = base address)  |
| startAddress     | integer  | 0 to sizeMax-1                           |
| pageSize         | integer  | 0 to sizeMax-1                           |
| memorySize       | integer  | 2^32  about 4giga                        |
| dataFile         | string   | Path of file                             |
| writePageLatency | integer  | in second,  2ms = 0.002                  |


## READ MEMORY WITHOUT MULTIPLEXING
#### read_Memory_WithoutMultiplexing

| Parametter                |   Type   |           Range                          |
| :------------------------:| :------: | :--------------------------------------: |
| start_address             | integer  | 2^32 about 4Giga                         |
| stop_address              | integer  | less than start address                  |
| bits8_or_bits16_DataSize  | integer  | true = 8 bits , false = 16 bits          |
| latency                   | integer  | 7  to  1695                              |

#### SIGNAL
    32 address bit
    A0 to A31  ->  A0-A7 ,B0-B7,C0-C7,D0-D7

    16 data bit
    D0-D15  -> E0-E7,F0-F7

    Control Bit
    G0 -> RST
    G1 -> CE
    G2 -> OE
    G3 -> WE
    G4 -> CLK
    G5 -> WP
    G6 -> ADV
    G7 -> NC (Not connected)


    CLK  <=  '0' ; --Not synchronous system used
    WP 	<=  '1'; --No write protect
    ADV 	<=  '0'; --In asynchronous mode, the address is latched when ADV# going high or continuously flows through if ADV# is held low.

    Port H not used
    H0-H7 -> Not used

#### USAGE
```ruby

#Dump 50 bytes from 0     0 to 49 = 59 bytes in 8 bits mode it is only 8 bits
time = Time.new
dump_size =50
check_SendAndReceivedData(HardAPI.read_Memory_WithoutMultiplexing(0,dump_size-1,true,500)) # true = 8 bits 500ns latency
time = Time.new - time - 1 #REMOVE THE LAST TIMEOUT TO CALCULATE THE EFFECTIVE SPEED
puts "DUMP #{((dump_size/time)).round(2)}Bytes/s   #{(dump_size)}Bytes in  #{time.round(4)} s"


#Dump from 2 to 512  in 16 bit  so,  (stop-start) +1(start included) =511 bytes but in 16 bits mode 1022 bytes
time = Time.new
start = 2
stop  = 512
check_SendAndReceivedData(HardAPI.read_Memory_WithoutMultiplexing(start,stop,false,1600))   #false = 16 bits  1600ns latency
time = Time.new - time - 1 #REMOVE THE LAST TIMEOUT TO CALCULATE THE EFFECTIVE SPEED
puts "DUMP #{((2*dump_size/time)).round(2)}Bytes/s   #{(2*dump_size)}Bytes in  #{time.round(4)} s"
```


## SPI INTERACT
#### spi_Interact

| Parametter   |   Type   |           Range                          |
| :-----------:| :------: | :--------------------------------------: |
| mode         | integer  | SPI mode 0,1,2,3                         |
| speed        |   byte   |Range 1-255  SPI clock =  150Mhz / (2*speed) tested from 3 to 255 (25Mhz to about 0.3Khz)  |
| payload      | integer  | Byte array want to send                  |

Return

    Same length array with answer of the slave

Max size for array

    4000 bytes


#### SIGNAL

Port A :
CS -> A0
SPI_CLK -> A1
MOSI -> A2
MISO -> A3

It is not possible to communicate at more than 37.50 Mhz because we have a sort of filter due to capacitance and impedance of the header and length of wires. (You can try more if you want for the moment we garanted 25Mhz)

#### SPEED MEMO

    N=0=1
    N	F (Mhz)
    3	25.00
    4	18.75
    5	15.00
    6	12.50
    7	10.71
    8	9.38
    10	7.50
    15	5.00
    19	3.95
    25	3.00
    37	2.03
    75	1.00
    150	0.50
    255	0.29


## SPI GENERIC DUMP


| Parametter   |   Type   |           Range                          |
| :-----------:| :------: | :--------------------------------------: |
| mode         | integer  | SPI mode 0,1,2,3                         |
| speed        |   byte   |Range 1-255  SPI clock =  150Mhz / (2*speed) tested from 3 to 255 (25Mhz to about 0.3Khz)  |
| readSpiCommand      | integer  | The read command (see datasheet but most of the time 0x03)                  |
| startAddress      | integer  | Start address (included) less than sizeMax -1             |             |
| stopAddress      | integer  |  Stop address (included) less than start address and less than sizeMax-1               |
| sizeMax      | integer  | Max 2^32 about 4Giga  in BYTE  8000 bytes = 8000*8 = 64000 bits = 64Kb memory in datasheet for example 25LC640                  |

#### SIGNAL

  Port A :
  CS -> A0
  SPI_CLK -> A1
  MOSI -> A2
  MISO -> A3

#### USAGE
```ruby
HardAPI.spi_Generic_Dump(mode: 0,speed: 3,readSpiCommand: 0x03,startAddress:0,stopAddress: 7999,: sizeMax: 8000
```

## SPI GENERIC IMPORT


| Parametter   |   Type   |           Range                          |
| :-----------:| :------: | :--------------------------------------: |
| mode         | integer  | SPI mode 0,1,2,3                         |
| speed        |   byte   |Range 1-255  SPI clock =  150Mhz / (2*speed) tested from 3 to 255 (25Mhz to about 0.3Khz)  |
| startAddress      | integer  | Start address (included) less than sizeMax -1             |             | pageSize      | integer  | Max 4000             |  
| dataFile      | string   | Path of file             |
| memorySize      | integer  | Max 2^32 about 4Giga  in BYTE  8000 bytes = 8000*8 = 64000 bits = 64Kb memory in datasheet for example 25LC640                  |
| writeSpiCommand      | integer  | The write command (see datasheet but most of the time 0x03) |  
| writePageLatency      | integer  | Time to wait after write cycle (see datasheet) |               | enableWriteSpiCommand  | integer  | The enable write latch command (see datasheet but most of the time 0x06) |   
| clearSpiCommand    | integer  | The bulk erase command only for flash (see datasheet) |   
| clearChipTime      | integer  | Time to wait after bulk erase (see datasheet) |   
| isFLASH            | integer  | True if a flash memory (bulk erase in this case) |   


#### SIGNAL

  Port A :
  CS -> A0
  SPI_CLK -> A1
  MOSI -> A2
  MISO -> A3

#### USAGE
```ruby
#SPI FLASH 25P40 4Mb (2048 x 256 x 8 )
#75 MHz max,  speed =  150Mhz / (2*frequency) = 150/(2*3) = 25Mhz
#256 byte page (2048 pages)
#Page program in 0.8ms
#Bulk erase: 4Mb in 4.5 s (TYP)
HardAPI.spi_Generic_Import(mode:0,speed:3,startAddress:0,pageSize:256,memorySize:524288,dataFile:"Flash.bin",writeSpiCommand:0x02,writePageLatency:0.008,enableWriteSpiCommand:0x06,clearSpiCommand:0xFF,clearChipTime:5,isFLASH:TRUE)
```

```ruby
#SPI EEPROM 25LC080  8Kb (1024 x 8)
#2Mhz max,  speed =  150Mhz / (2*frequency) = 150/(2*2) = 37,5 = 38, check to be sure : 150/(2*38) = 1,97 Mhz perfect less than 2Mhz !
#1024 x 8-bit organization
#16 byte page (64 pages)
#Page programm : 5 ms max.
#clearSpiCommand not used in case of EEPROM
HardAPI.spi_Generic_Import(mode:0,speed:6,startAddress:0,pageSize:16,memorySize:1024,dataFile:"EEPROM.bin",writeSpiCommand:0x02,writePageLatency:0.005,enableWriteSpiCommand:0x06,clearSpiCommand:0xC7,clearChipTime:1,isFLASH:FALSE)
```

## TEST INTERACT WRITE
test_InteractWrite

parametter
64 bits data (  0x00FF00FF00FF00FF)

return the same data written ( loopback)

## TEST INTERACT READ
test_InteractRead
return 64 bits data (  0x00FF00FF00FF00FF)

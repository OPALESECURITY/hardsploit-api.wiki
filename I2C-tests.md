# I2C Tests

## Single Chip 24LC64

### Case 1 - write and erase the begining of the memory :

 - Dump to see the value of the first 32 bytes
 - Write 0xFF at the first 32 bytes
 - Dump, you should see FF's at the first 32 bytes
 - Write "Opale Security" at address 0xA
 - Dump, you should see "Opale Security" from address 0xA to 0x17
 - Write 0xFF at the first 32 bytes
 - Dump, "Opale Security" should have been erased from the first 32 bytes

### Case 2 - write and erase in the middle of the memory :

 - Dump to see the value of the 32 bytes at 0x7d0 (2000)
 - Write 32 0xFF from 0x7d0
 - Dump, you should see 32 FF's at 0x7d0
 - Write "Opale Security" at address 0x7d0
 - Dump, you should see "Opale Security" from address 0x7d0 to 0x7dd (2000 to 2014)
 - Write 32 0xFF from 0x7d0
 - Dump, "Opale Security" should have been erased from the addresses 0x7d0 to 0x7dd

### Case 3 - write and erase the end of the memory :

 - Dump to see the value of the last 32 bytes
 - Write 0xFF at the last 32 bytes
 - Dump, you should see FF's at the last 32 bytes
 - Write "Opale Security" at address 0xFEF (4079)
 - Dump, you should see "Opale Security" from address 0xFF2 to 0xFFF (4082 to 4095)
 - Write 0xFF at the last 32 bytes
 - Dump, "Opale Security" should have been erased from the last 32 bytes

### Case 4 - write a full page at the begining of the memory : 

 - Dump to see the value of the first 32 bytes
 - Write 0xFF at the first 32 bytes
 - Dump, you should see FF's at the first 32 bytes
 - Write "01020304050607080910111213141516" at 0x0
 - Dump, you should see "01020304050607080910111213141516" from 0x0 to 0x20
 
## Multiple Chips 24LC64 on a single bus

### Case 1 - Bus scan

- Do a bus scan
- You should see a pair of base address for each chip, one for readding, the other for writing.

### Case 2 - write something different in every chip of the bus, but at the same address

 #### Do a bus scan to recover the base read / write addresses of the chips, and repeat these steps for each paire of base read / write address in the tab.

 - Read 32 bytes from 0x0 to see the value of the first 32 bytes
 - Write 0xFF at the first 32 bytes
 - Read at 0x0, you should see FF's at the first 32 bytes
 - Write a word of your choice at 0x0

 - Once all the writing is done, now start to dump from 0x0 at every base read address, and you should see the words you have written, corresponding to each chip you have written into, at 0x0.

 #### Do this if possible
 - Disconnect the second chip from the bus, and wire it individually to the Hardsploit board
 - Do a bus scan to recover the read / write address of this particular chip
 - read 32 bytes from 0x0, you should see the word you have written followed by FFs.
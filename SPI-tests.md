# SPI Tests

### Case 1 - Simply link MISO and MOSI

- Wire MISO and MOSI together on the Hardsploit board (use the wiring window from an existing SPI chip if needed)
- Do any command from an existing SPI chip in the database
- You should see the exact same bytes values in the two columns (send and recieve).

## Chip M25P40 (refer to the component's datasheet to get the instructions values)

### Case 2 - write and read at the beggining of the memory

- Send a write enable instruction
- Send a Bulk erase instruction 
- Send a write enable instruction 
- Write "Opale Security" at address 0x0
- Send a write disable instruction 
- Read 14 bytes at the address 0x0
- You should see "Opale Security" in the "recieve" column
- Read 8 bytes at the address 0x6
- You should see "Security" in the "recieve" column

### Case 3 - partial dump without offset

- Send a write enable instruction
- Send a Bulk erase instruction 
- Send a write enable instruction
- Write "Opale Security" at address 0x0
- Send a write disable instruction
- Set the dump start address at 0 and the dump stop address at 0xD
- Do a simple dump
- The resulting file should contain only "Opale Security"

### Case 4 - partial dump with offset

- Send a write enable instruction
- Send a Bulk erase instruction 
- Send a write enable instruction
- Write "Opale Security" at address 0x100
- Send a write disable instruction
- Set the dump start address at 0x100 and the dump stop address at 0x10D
- Do a simple dump
- The resulting file should contain only "Opale Security"
- Set the dump start address at 0x106 and the dump stop address at 0x10D
- Do a simple dump
- The resulting file should contain only "Security"
- Set the dump start address at 0x100 and the dump stop address at 0x105
- Do a simple dump
- The resulting file should contain only "Opale"


### Case 5 - Full dump with empty memory, then after writing at various addresses

- Send a write enable instruction
- Send a Bulk erase instruction
- Do a full dump
- The resulting file should contain only FFs
- Send a write enable instruction
- Write "Opale Security" at address 0x0
- Send a write enable instruction
- Write "Hardsploit" at address 0x100
- Send a write enable instruction
- Write "AWESOME" at address 0x70000
- Do a full Dump
- The resulting file should contain "Opale Security" at address 0x0, "Hardsploit" at address 0x100 and "AWESOME" at address 0x70000 (458752 in decimal)
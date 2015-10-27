# Parallel tests

## NOTE : Hardsploit is not able to easily write in parallel memory. For these tests cases, you should use a chip of which you already know the content.

## Chip P33-65nm (wordsize : 8bits)

### Case 1: Simple dump of 1 byte

- Set the start address to 0 and the stop address to 0
- Do a simple dump (pay attention to the wordsize)
- The resulting file should contain only the first byte of the memory
- Set the start address to 1 and the stop address to 1
- Do a simple dump (pay attention to the wordsize)
- The resulting file should contain only the second byte of the memory

### Case 2: Simple dump of a region

- Select a region of the memory you want to recover with a simple dump by setting the start and stop address accordingly
- Do a simple dump (pay attention to the wordsize)
- The resulting file should contain the region of the memory you selected.

### Case 2: Full dump

- Set the total size with the ammount of bytes present in the memory (refer to the component's datasheet to get this value)
- Do a full dump (pay attention to the wordsize)
- The resulting file should be an exact copy of the memory
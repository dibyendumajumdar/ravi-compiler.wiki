## Algorithm 

1. Set again to false
2. Iterate through blocks looking for blocks such that there is no empty path from entry bloc to those blocks. When such a block is found delete it and adjust predecessor and successor functions to reflect its having been removed. Set again to true.
3. If again ho to step 1
4. Adjust the block and related data structures to compact the blocks.


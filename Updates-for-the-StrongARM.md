## Updates for the StrongARM

#### Earlier ARM processors had either no cache or a small unified data and instruction cache.

The StrongARM which took ARM speeds in the Acorn RISC PC up to 200Mhz the later Iyonix and all subsequent processors have separate data and code caches.

To run on these systems the FORTH compiler has to update the cache every time a word is added.
There is a RISC OS swi to synchronize the cache.

Originally I just used the option to synchronize the cache globally.

Recently with large memory sizes it has become important not to sync the whole of memory.

Remember that the function is called for every new word created.

Its not a problem interactively; but has a serious impact when recompiling the kernel.

The OS call takes a region; it works when 

```FORTH
\ sync the last few pages
code syncCode
  ldr r0, dp
  mov r1, # 0
  begin
    tst r0, # 3
  0<> while
    strb r1, [ r0 ], # 1
  repeat
  mov r2, r0
  sub r1, r0, # 8192
  mov r0, # 1
  swi " OS_SynchroniseCodeAreas"
next c;

```

This function gets called whenever new words are added.

Remember that in FORTH a variable or constant is also code.

Since FORTH words are small the function only needs to synch the code from the dictionary pointer backwards for around 8k to work without problems.

If you do need large data structures; it is recommended to keep them as data and malloc memory from the heap for them; rather than alloting them in the dictionary.







SRB32X runs and records demos at 15 frames per second. Demo data is stored in lumps that begin with "DEMO", followed by a single-digit number. DEMO1 is always the first demo to run. The game will cycle through these in ascending until a demo is not found, in which case it will start back at DEMO1 again.

***

The demo header is in the following format:

`long: "IDMO"`  
`byte: unused`  
`byte: map`

Following the header, a series of entries are stored in the lump that indicate which buttons are pressed, and for how long. The format looks like this:

`entry 1 {`  
  `byte: count 1 (0 = one frame, 1 = two frames, etc.)`  
  `byte: buttons (bits: SACBRLDU)`  
  `byte: count 2 (added to count 1; only present if count 1 is 255)`  
  `byte: count 3 (added to count 1; only present if count 2 is 255)`  
  `...`  
  `byte: count n`  
`}`

Each entry has a minimum of one count byte, and one button mask byte. If the count value is maxed out at 255, a second count value will be stored after the button mask. Each time a count is maxed out, another count byte will appear, until a value less than 255 is recorded.

Entries will continue to appear until the START button is recorded in a button mask, in which case the demo is terminated.

***

To setup the game to record a new demo, the "REC_INPUT_THREE_BUTTON_DEMO" flag must first be enabled in the Makefile. Do a "make clean", and then a full build of the ROM.

Now load the game, and immediately you will be taken to the starting map you wish to record. The recording will end either when you press START, or after 30 seconds of play.

To retrieve a recorded demo, you must look in RAM (this can be done through a savestate). Search for "IDMO". From there, you can copy bytes to a new file. The last two bytes should both be 'FF'.
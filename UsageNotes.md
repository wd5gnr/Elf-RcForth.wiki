Loading files
===
You can use the elf2K-xfer code to upload ASCII text to the prompt with the Linux terminal Minicom. You can also use a slow terminal or a terminal that will insert pauses between characters and lines, but elf2k-xfer is more efficient. See https://github.com/wd5gnr/elf2k-xfr.

The settings for the File upload is: elf2k-xfer -c k -n 1 -e r

You can also load binary saved files using XModem. Again, you have to go slow or pace the upload. 

Here's the script I use with Minicom:
```
#!/bin/bash
# Slow XMODEM for 1802 and other disadvantaged serial devices
DELAY=10000  # microseconds so, 10ms (which is the default, BTW)
# for logging
# tee /tmp/sxin.txt | sx -vvvv "$1" | tee /tmp/sxout.txt | /home/alw/projects/embedded/1802/1802home/slowdown $DELAY
# normal
sx -vv "$1" | slowdown $DELAY
# you would think pv would work for this, but its rate limiting doesn't space out the characters so...
```

You also need the "slowdown" program which looks like this:
```
// This file reads from a pipe and feeds the output slowly to the other side
// By default, the delay is 10ms (10000us) but you can put a numeric argument
// to change it (e.g., slowdown 1000 for 1 ms.

// Al Williams
// Why? Because old microcontrollers bitbanging serial ports can't keep up
// with things like XMODEM without some throttling

#include <stdio.h>
#include <unistd.h>
#include <stdlib.h>

int main(int argc, char *argv[])
{
  char eof=0;
  unsigned int delay=10000;
  if (argc>1) delay=atoi(argv[1]);
  while (!eof)
    {
      int c;
      int rv;
      rv=read(STDIN_FILENO, &c, 1);
      if (rv<=0) eof=1;
      if (rv==1)
        {
          usleep(delay);
          write(STDOUT_FILENO,&c,1);
        }
    }
  return 0;
}
```

Saving Files
===
Saving is much easier. You can log output from the terminal or use Xmodem with no special concerns.

The LIST word is useful for logging output. You can then edit the log to make a file you can send back into the system with elf2k-xfer.

Check out the [videos](Videos).

Using HERE and ->HERE
===
You can carefully manipulate the here address:
: MARK HERE SWAP ! ; \ ( addr -- )  - Mark our place in the word list
: UNMARK @ ->HERE 0 HERE ! ;  \ ( addr -- ) - Remove everything back to the marker.

Example:

VARIABLE MARKER
MARKER MARK   \ remember this spot
: TEST 123 ;
: TEST1 456 ;
\ Now you can use these words, see them, etc.
MARKER UNMARK
\ Now those two words are gone

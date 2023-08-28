The New Compile Buffer System
===
The latest versions take a radical change from the old approach (I should have bumped it to 0.5). 

In the original, everything you type at the prompt was parsed to working storage. This is fine for most things. If you have a : or VARIABLE
then it was already where it needed to be. The system just arranged to move the working storage forward. This is why you couldn't have a 
VARIABLE inside a : definition (still not recommended, but you can do it; see below). It was also a problem with ALLOT where working with
your memory allocation would screw with the rest of the line. The original code didn't allow for things after certain words for this reason.

The new system uses an additional 256 byte of RAM. What you type gets compiled there. This means : and VARIABLE definitions have to be copied 
which take a little extra time. But it also greatly simplifies the code and avoids problems with ALLOT.

While I don't recommend it, you can now do this:
```
: DEMO VARIABLE X VARIABLE Y 10 X ! 20 Y ! 30 X @ Y @ + + . FORGET Y FORGET X ;
```
However, if you don't forget the variables, you will make new copies every time and waste memory. Might be a good place for a Marker (see below).

Loading files
===
You can use the elf2K-xfer code to upload ASCII text to the prompt with the Linux terminal Minicom. You can also use a slow terminal or a terminal that will insert pauses between characters and lines, but elf2k-xfer is more efficient. See https://github.com/wd5gnr/elf2k-xfr.

The settings for the File upload is: elf2k-xfer -c k -n 1 -e r

You can also load binary saved files using XModem. Again, you have to go slow or pace the upload. The file will wipe out whatever you have, though,
so if you just want to pick and choose things to load, you might want to stick with text.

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


Machine Language
===
The EXEC word can call any address. So you could call, say, a BIOS routine, put code in a variable, or call the stack.

The examples directory has examples of the first two. To see how to call the stack look at these words:
```
: STGBRK 0xD500 0x79D1 SP@ EXEC DROP DROP DROP ;
: BLKBRK 0x68D5 SP@ EXEC DROP DROP ; 
```


About BLOAD
====
Bload loads the extended words from ROM. It also resets just about everything including BASE and wipes out any words you already have (other than core
words, of course). When you start, BLOAD runs automagically. If you want to save the space, you can issue a NEW command to reset. If you want the 
extended words again, you can BLOAD them explicitly.

If you only want some of the extended words, LIST them and save them, deleting the words you don't want. You could also FORGET them and then LIST.

Then do a NEW and load the text file. You can then save it using SAVE if you want to restore it to that state again.

In the latest versions, there are two sets of extended words: the core set and the extended set. The core words load on each startup and on new.
If you set up auto loading in the config file, startup will also load the extended words. 

Using HERE and ->HERE
===
You can carefully manipulate the here address:
: MARK HERE SWAP ! ; \ ( addr -- )  - Mark our place in the word list
: UNMARK @ ->HERE 0 HERE ! ;  \ ( addr -- ) - Remove everything back to the marker.

Example:
```
VARIABLE MARKER
MARKER MARK   \ remember this spot
: TEST 123 ;
: TEST1 456 ;
\ Now you can use these words, see them, etc.
MARKER UNMARK
\ Now those two words are gone
```
Side Effect of Compiling
===
Every line you enter is put in a buffer and then compiled into the workspace before it is executed. (NOT TRUE ANYMORE).

This is why you can't have anything after a variable. The extra space would overwrite the rest of the line. Even if you accounted for that in compile,
an ALLOT would kill you. It also makes it a little hard to keep going after a colon definition, since you have to write to the end of it, too. At least that's a known amount, though.

This also means things like HEX and DECIMAL don't work until THE NEXT LINE. So you can't write:

```
DECIMAL 10 HEX 10 - DECIMAL . 
```
Keep in mind that the base only changes how you enter and see the numbers. Once they are stored they are what they are. So:

```
HEX
VARIABLE FOO
10 FOO !
DECIMAL
FOO @ .
```
You get 16, not 10. Same for colon definitions. The numbers are whatever they are and they will look HEX or DECIMAL, depending on what mode you are in.
However, you can control output. For example:

```
: HEXOUT 0x10 BASE @ -ROT BASE ! . BASE ! ;   \ Output in hex without changing BASE for the user
```

Other words that terminate things are NEW and BLOAD.


***


Check out the [videos](Videos).

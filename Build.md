I build with a modifed versino of [RC/ASM](https://github.com/wd5gnr/RcAsm). Options: -v -h -l -x -d1802 -DELF2K -DSTGROM

Near the top of Forth.asm is a configuration suitable for running from RAM. Set CODE to your origin. You also need to set RAMBASE and, if you have it, the address of the XMODEM code.

```
UART_SELECT
UART_DATA - I/O ports for UART, if any. Only needed for KEY? and if you have bitbang serial, KEY? won't work anyway.
```
Options are in forthconfig.inc:
```
BLOAD_TEXT - suggested. Allows extended words to be loaded by default and using BLOAD command.
BLOAD_BIN - The old bload command. Not in sync with new code.
NO_BLOAD - Don't provide BLOAD at all.
USE_CBUFFER - Compile to fixed workspace instead of working memory (recommended; NOT defining this is not well supported in recent versions)
FIND_LAST - Recommended. Enables the "new" word finder which can search for the first or last word in the dictionary.
def_option - Set default options (probably 0; see below)
LEAN_EXTENDED - Define if you don't want optional extended words
OPT_BY_CALL - If defined, use a subroutine to read options. This is slower but smaller
INLINE_GETVAR - If defined, use inline code for some variable access to improve speed (but makes ROM larger
```

Options:
---
* 1 - Set to supress spaces after output number
* 2 - Set to search dictionary for first def instead of last def
* 4 - Set to output 4 digit hex numbers always
* 32 - SEE/LIST do not dump variable data if set
* 64 - Turn of debugging
* 128 - Turn on debugging

Words
---
You can put words in extcore.inc, extended.inc, and custom.in. You can put words in as ASCII:
```
   db ': FOO 3 *;',0
```
Or use tokens:
```
   db FCOLON,'FOO',T_NUM,0,3,FMUL,FSEMI,0
```
Or mix and match:
```
   db  FCOLON,'FOO 3 *', FSEMI,0
```

The token names are near the top of forth.asm and a token will end a text token. So while an extra space will work, it isn't required:
```
    db FCOLON,'FOO ', FMUL,FSEMI,0
    db FCOLON,'FOO',FMUL,FSEMI,0
```

In custom.inc you should put a word called INIT even if it is empty. It will execute after the core extended words and your custom words and then will be removed. You can add anything, not just word definitions int the three files. For example, the "Wait" message at the start of loading is just some code at the start of the definitions. 


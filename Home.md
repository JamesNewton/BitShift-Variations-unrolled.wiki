Welcome to the BitShift-Variations-unrolled wiki!

A few notes about how this works. The *nix command line utility aplay is typically used to dump .wav or other sound files to the speaker, but it can also read from stdin via a pipe. In that case, it defaults to accepting single characters as waveform heights and sends them to the speaker at 8000 values per second. For example, if you enter the following on the command line:
````
(for ((i=512;i>0;--i)); do echo -n "WC=5=CWksu"; done;) | aplay
````
You should hear a nice beep for a half second or so. 0.786 seconds actually: (12*512)/8000. The 12 letter string "WC:5:CWksusk" is 87,67,58,53,58,67,87,107,115,117,115,107 in [ASCII](http://techref.massmind.org/techref/ascii.htm) or more or less a sine wave:<br>
![](https://user-images.githubusercontent.com/419392/69988274-314f1c80-14f6-11ea-9487-fae9989fb926.png)

For a nice loud square wave at a higher frequency, you can try:
````
 (for ((i=512;i>0;--i)); do echo -n "    zzzz"; done;) | aplay
````

The distance between the first set of letters and the last gives you the volume. So 
````
 (for ((i=512;i>0;--i)); do echo -n "aaaabbbb"; done;) | aplay
````
is very quite.


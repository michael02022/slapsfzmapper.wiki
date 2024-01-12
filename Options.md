## -opt / --options
Here you can see what kind of options you have to apply to the mapping.

Usage: `-opt "metadata fix-endloop"`

### metadata
Basically it reads the WAV/AIFF sample chunks inside of the file to get:
* start loop
* end loop
* root key
* tune
* loop mode (using the opcodes `loop_type` and `loop_mode`)

This also applies to FLAC files converted with the `--keep-foreign-metadata` argument.
https://xiph.org/flac/documentation_tools_flac.html

The reason for this is because not all SFZ players supports those chunks inside of FLAC files (like Sforzando), and I hate to store uncompressed PCM samples due to space issues. So I recommend to always embed this metadata in the SFZ file if you use FLAC files for the samples.

### fix-endloop
When it comes to sample converters, there is a confusion about the data stored in the loop points. It turns out, **you do not have to apply a +1 to the embedded value in the chunks**, because if you do that, the loop end up broken. That's why we have this. Basically it does a -1 to the `loop_end` opcode, so it restores the meant value for those kind of situations.

### byte-root
This will use the root MIDI value from the sample byte chunks instead of a string element from The List. Make sure all samples has a coherent value for this to work properly. No need to use root/cN when this is enabled.

### fix-tune
For some reason, sometimes the tune is inverted in the sample chunks. So this will invert them (from negative to positive and viceversa.)

### ignore-root
This one is for non-melodic instruments such as percussions and drums that has velocities and round robins. Pretty much it wil make the root of all listed samples as MIDI note 60. Combine it with `-spr "none"` so the sample will be only in `key=60`

### key-verbose
The spread `none` will generate the region with the opcode `key`. If for some reason you need the full opcodes `pitch_keycenter` `lokey` and `hikey`, this will enable that.
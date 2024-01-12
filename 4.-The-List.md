# -ls / --list
Write which kind are the elements from the filename based on the separator. This list is very important due to the esential data that implies.
These lists of types of data only will be applied to filenames that has the same size of elements. For example, `-ls "name velraw c4"` is 3 elements of size, so it will only list the files that has the same size of elements in their filename:
```
================
Piano_110_g4.wav
================
-sep "_"
--------
-ls  "name velraw c4"
 |      v     v    v
 └>  Piano _ 110 _ g5.wav
           ^     ^
          sep   sep
OK -------------------

================
Piano_110_g4_rr2.wav
================
SKIPPED (ls has 3, this one 4)
```

The list of types of data are:
## Root key
### root
The element is a number value, being the MIDI note of the sample, if it contains characters, those will be ignored (only will take the numbers.)
### cN (c3, c4, c5, ...)
This one is special, if you write `c4`, you are telling two things with this: this element is a **string** and, it represents a **note name** (C, D, E, F, G, A, B), and the center (MIDI note 60) for these note names is C4.

It will detect automatically the MIDI equivalent of this. And it does supports very odd ways of note naming, such as (these examples) `F#4`, `F4#`, `EF4`, `EB4`, (yeah, for flat notes they used b/B or f/F)... This also includes lower case and upper case variants.

Also, it can detect note names with trash/extra characters, like these ones:

`(EF4)`
`"G6dataBœ"`
`"D 2   "`
`"A 1"`
`"C# 1"`

## Velocity
### velraw
Basically it works the same as root but applied to velocity numbers.

### veldict
This is for a specific string associated with a velocity value based on a dictionary. The dictionaries are found in the folder `dict` which contains three common templates (the typical dynamic notations). The syntax is very simple:
```
string=number
```
the default dictionary is `veldict_a.txt`, and if you want to specify a dictionary, use `-dict` or `--dictionary` and then write `"your_custom_dict"` which is refering to `your_custom_dict.txt` in the folder `dict`

At the end It will be something like this: `-ls "root veldict" -dict "my_custom_dict"`

### veldyn
This one is for non-specific velocity number, and more likely to a relative loudness (such as `vl1`, `vl2`, `vl3`, ...). This means the lower value is the quiest one and the higher value is the loudest one in a sort manner. So, the tool has to generate a curve based on this and give a velocity value based on the result. The default curve is linear, the user can configure this with the `-crv / --curve` argument.
#### -crv / --curve
You have some templates already, being `c-5` `c-4` `c-3` `c-2` `c-1` `c` `c+1` `c+2` `c+3` `c+4` `c+5` so you'll write `-crv "c+2"` to apply that curve for the velocities.
Also, you can use custom numbers like this: `-crv "0.76"`, but it's very tricky to use.
If you want a visual representation of these curves, check this website: https://sfzformat.com/misc/amp_velcurve_N_gen

Another feature is, sometimes, due the curve starting at 1, some mappings won't sound good. For this, the user can specify the floor for the curve, being a velocity value. If you write `-crv "c+2 20"` the curve will start at 20 instead of 1
## Naming
### name
Another special feature, it let you assign a string or a series of strings elements as the name of the sfz file (and therefore the filenames/mappings are listed based on that name), this is useful when you have a ton of diferent variations or versions of the same instrument inside a folder or those are different instruments. This is the only element that you can use it more than one time.
```
================
SaxAlto_Sus_vl1_G4.flac
...
SaxAlto_Vib_vl1_G4.flac
...
SaxAlto_Stac_vl1_G4.flac
...
SaxTenor_Sus_vl1_G4.flac
...
SaxTenor_Vib_vl1_G4.flac
...
SaxTenor_Stac_vl1_G4.flac
...
================
-sep "_"
--------
-ls  "name name veldyn c4"
 |    v     v     v     v
 └>  Sax _ Sus _ vl1 _ G4.flac
         ^     ^     ^
        sep   sep   sep
OK -------------------
================
SaxAlto_Sus.sfz written.
SaxAlto_Vib.sfz written.
SaxAlto_Stac.sfz written.
SaxTenor_Sus.sfz written.
SaxTenor_Vib.sfz written.
SaxTenor_Stac.sfz written.
```
## Round Robin
### rr
This is to assign a string element as the round robin of the sample and generates the round robin opcodes to each listed group inside of the sfz file. Works like `name` but modified for round robin.

## Miscellaneous
### ign (ignore)
This one just ignores the string element. Normally data that we don't care or we don't need.

Here a silly example:
```
GT_xd_BASS_a0_f_rr1.wav
GT_xd_BASS_a0_f_rr2.wav
GT_xd_BASS_a0_f_rr3.wav
...
GT_xd_ELEC_a2_f_rr1.wav
GT_xd_ELEC_a2_f_rr2.wav
GT_xd_ELEC_a2_f_rr3.wav
...
=====================
-ls "name ign name c4 veldict rr"
```

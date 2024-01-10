# -spr / --spread
The usage is `-spr "lo hi"`
This one means, how exactly you are going to spread the regions between root values (being root note and velocity note)? The first one is for key/root note, and the next one is for velocity. If you write only one (like `-spr "lo"`) this only affects the root note, while the velocity will use the default value. If you don't use this argument, it will use `lo hi` as default (since this is the most used and extended spread for samples.)

## Type of spreads
Depending of the spread, it will sound slighty different the mapping, but normally, the samples are meant to be spreaded as low. While for velocity, are meant to be spreaded as high.

### lo (low)
Number is the start of the key/velocity (so it will split when the next sample starts).
```
           {here the split starts}
           v
------------------------
///////////|+++++|*****
///////////|+++++|*****
33333333333|66666|99999
________________________
| [] [] |  []  []  []  |
0    3     6     9     127
```

### hi (high)
Number is the end of the key/velocity

```
    {here the split starts}
     v
------------------------
/////|+++++|***********
/////|+++++|***********
33333|66666|99999999999
________________________
| [] [] |  []  []  []  |
0    3     6     9     127
```
### none
No spread, so the root key will be only one key of size for the region, same thing for velocity if applied.
```
------------------------
     |/|   |+|   |*|
     |/|   |+|   |*|
     |3|   |6|   |9|
________________________
| [] [] |  []  []  []  |
0    3     6     9     127
```
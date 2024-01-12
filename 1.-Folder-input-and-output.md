# Arguments
## -i / --folderin
The **full path** where contains samples. It will search for samples. These files must have an extension. The current list of extensions are:
* wav
* aiff
* aif
* aifc
* flac
* ogg

## -o / --folderout
The usage of this one is special. Since it has different behaviours.
Keep in mind this will generate a `default_path` opcode and automatically generates the path to the samples for the sfz file.

### Specifing the name for the generated sfz file
To enable this, you must to add the .sfz extension

This can be done in two ways:
#### -o "my\full\path\PIANO.sfz"
It means you want to save the generated sfz file into that specific path *AND* save it with the name `PIANO.sfz`

#### -o "PIANO.sfz"
It means you want to save the generated sfz file **a folder back** based on the input folder path with the name `PIANO.sfz`

##### Name is listed
if `name` is present in The List, it will add an index for each identified `name` in the folder:
```
PIANO-0.sfz
PIANO-1.sfz
PIANO-2.sfz
...
```
### No specifing the name
if you don't specify the name, the name will be taken from two sources: the `name` present in The List or the folder name that contains the samples.

If you want to only specify the output folder path, a `-o "my\full\path"` is the answer.

If you don't use the `-o` command, then the generated sfz file will be saved **a folder back** based on the input folder path.

If you want to save the generated sfz file inside of the same input folder, then write `-o "*"`. For this use case, it won't use the `default_path` opcode
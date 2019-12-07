You can change the behavior of AABA via a configuration file. By default, AABA uses the file `aaba.yaml` in your current working directory if it exists, or the file [config.yaml](https://github.com/alexanderkoller/aaba/blob/master/src/main/resources/config.yaml) from the AABA source code if an `aaba.yaml` file does not exist. You can also specify a different configuration file with the `-c` command-line option.

The default configuration file looks like this:

```
arranger: Automatically arranged by AABA

scores:
  harmonyLeaps: -20
  parallelOctaves: -20
  tenorCrossing: -10
  unisonNotes: -50
  wideSpread: -20

voiceParts:
  - name: Tenor
    bottom: G3
    top: B4
  - name: Lead
    bottom: C3
    top: G4
  - name: Baritone
    bottom: C3
    top: G4
  - name: Bass
    bottom: F2
    top: C4

clefs:
  - treble-8
  - bass
```

This configuration file specifies the following things:
* The "arranger" string which will be printed at the top of the sheet music.
* The scores for the different [arranging rules](https://github.com/alexanderkoller/aaba/wiki/Arranging-Rules).
* The voice parts in the arrangement with their ranges. There must be one entry for each of the parts `Tenor`, `Lead`, `Baritone`, and `Bass`.
* The clefs to be used for the upper and lower systems of the arrangement, in basic [AABA notation](http://abcnotation.com/wiki/abc:standard:v2.0#clefs). Currently supported clefs are `treble-8` (male lead), `bass` (male bass), `treble` (female lead), and `bass+8` (female bass).

An example configuration for female arrangements is in [examples/female.yaml](https://github.com/alexanderkoller/aaba/blob/master/examples/female.yaml). Feel free to make your own copy of one of these configuration files and edit it as you like.



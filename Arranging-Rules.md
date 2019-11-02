The program implements a number of constraints and preferences on voicings and voice leadings, which are explained below. These rules are just a first step, and will be extended in the future.

## Voicings

The following features measure the quality of a specific voicing of a chord.

### Must use all notes of chord

A voicing which does not use all the notes in the chord is forbidden.

### Bass must use legal note of chord

In major chords, the bass part must be on the root or fifth. In minor chords, it must be on the root, third, or fifth.

### Tenor likes to be highest note

Voicings in which the tenor is lower than the lead or baritone are dispreferred, with a penalty of `tenorCrossing` (default -10).

### Bass really likes to be lowest note

Voicings in which the bass is not the lowest note are currently forbidden. In the future, they should probably only be strongly dispreferred.

### Avoid unison

Voicings in which two parts sing the same note are dispreferred, with a penalty of `unisonNotes` (default -50).

### Avoid very wide spread

Voicings in which the highest and lowest part are further apart than an octave plus a fifth are dispreferred, with a penalty of `wideSpread` (default -20).

## Voice leading

The following features measure how good the voice leading in the arrangement is.

### Penalize wide leaps

Note-to-note movements where the Tenor or Baritone line leap by more than a minor third in either direction are dispreferred, with a penalty of `harmonyLeaps` (currently -20).

### Avoid parallel octaves

Two parts moving in parallel octaves are dispreferred, with a penalty of `parallelOctaves` (currently -20).


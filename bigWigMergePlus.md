# bigWigMergePlus

It's a command-line tool that merges bigWig files together, optionally slicing them to a particular chromosome+position range.

## Why?

It is not possible to do so in a single call with existing tools. It combines functionality from `bigWigMerge`, `bigWigToWig`, `wigToBigWig`, and `bedGraphToBigWig`.

## Installation

Go to the [releases](https://github.com/c3g/kent/releases) page and grab the latest one.

## Warning

I'd like to note that one must exert caution when choosing files to merge. One must be aware that a bigWig files only contains the signal for an experience, but no metadata about the possible output range that can be produced by the experience.

Par exemple, prennons l'expérience A qui peut produire des résultats de 0-100, et qui produit un bigWig A avec des résultats allant de 0-60.
Puis l'expérience B qui peut produire des résultats allant de 0-50, et qui produit un bigWig B avec des résultats sur tout le co-domaine, soit 0-50.
Si on tente de combiner les bigWig A et B, bigWigMergePlus ne connait pas les ranges originaux, tout ce qu'on voit c'est un bigWig allant de 0-60, et un autre allant de 0-50. On peut donc essayer de les combiner en les pondérant par rapport à leur maximum respectifs (60 et 50) mais c'est de toute évidence incorrect, il faudrait les pondérer par rapport au maximum de leur expérience respectives (100 et 50).
Dans l'état actuel des choses, il faut donc de préférence des expériences ayant un même output range.

For example, take experience A that can produce results from 0-100, and that produces an actual bigWig A with results from 0-60. Then, take experience B that can produce results from 0-50, and that produces an actual bigWig B with results on the full output range, 0-50.
If we try to merge bigWigs A and B, `bigWigMergePlus` doesn't know the original ranges; all it sees is a bigWig going from 0-60 and another one going from 0-50. If we try to combine them by weighting them according to their maximal values (60 and 50), we'd be making a mistake; we'd need to weight them according to their experiences' maximal values (100 and 50). Therefore, it's better that bigWigs are produced from experiences with the same output range.

`bigWigMergePlus` uses a simple average by default, without weighting. The `-normalize` option introduces the behavior described above which is wrong UNLESS both bigWigs have values on the full possible output range.

## Documentation

All parameters below are optional.

```
   -position=chr1:0-100   - Range to merge (default: none)
```
Specifies which slice of the bigWig to merge.

```
   -range=0-1000          - Range of output values (default: none)
```
If present, the output bigWig will have values in this range.

```
   -threshold=0.0         - Don't output values at or below this threshold. (default: 0.0)
```
Minimum value under which no data is written to the bigWig.

```
   -normalize             - Use values weighted according to each file maximum (default: false)
```
Normalize bigWigs according to their maximal values.

```
   -compress              - Compress output bigwig (default: false)
```
Compress the output bigWig.

```
   -deviation=std-dev.bw  - Path to output standard-deviation file (default: none)
```
If specified, creates a standard-deviation bigWig.

```
   -deviationDefault=0.0  - When calculating standard-deviation, assign this value for tracks
                            that have no value at some position. Should be a neutral element.
                            The minimum value of the -range option would be a good value, otherwise
                            "0" could be correct.
                            (default: none, track not used in std-dev. calculation at unkown positions)
```
The default value when a track doesn't have a value at a certain position.

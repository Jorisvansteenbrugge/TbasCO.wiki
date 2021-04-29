# Input data

### The Expression data
TbasCO's main input file is a table of RNAseq counts per gene for different samples. TbasCO uses mandatory column naming, 

 * Samples always start with 'Sample' followed by a number
 * The gene annotation column has to be called "Annotation"
 * The genome names are in the column with the name "Bin"

| Sample1| Sample2| Sample3| Sample4| Sample5| Sample6|Annotation |Bin |
|-------:|-------:|-------:|-------:|-------:|-------:|:----------|:---|
|      71|      36|     113|      36|     229|     101|K00001           |Genome_A  |
|    1308|     631|    3552|    1188|    4192|    2610| K00002          |Genome_A  |
|     225|     119|     478|     176|     698|     893| K00003          |Genome_A  |
|      64|      39|     117|      63|     250|     235|           |Genome_B  |
|      20|       4|      36|      18|      42|      41|K07473           |Genome_B  |
|      72|      60|      71|      38|     130|     107|K07473     |Genome_B  |
|  ..|..|..|..|..|..|..|..|


***
### Trait library
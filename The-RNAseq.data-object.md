Strictly speaking RNAseq.data is a list returned by the `Pre_process_input` [function](https://github.com/Jorisvansteenbrugge/TcT/blob/master/R/preprocess.R#L16).

When looking at the structure of the object instance in R we can see that the RNAseq.data consist of a separate `table` and `features` object.

```{r}
> str(RNAseq.data)

List of 2
 $ table   :'data.frame':	121721 obs. of  15 variables:
  .. .. .. [list output truncated]
 $ features:List of 5
  .. .. .. [list output truncated]
```
#### RNAseq.data$table
The RNAseq.data$table object represents the RNA seq data that was loaded into the program.

|Gene          | Sample1| Sample2| Sample3| Sample4| Sample5| Sample6|Annotation |Bin |
|:-------------|-------:|-------:|-------:|-------:|-------:|-------:|:----------|:---|
|CAP2UW1_00001 |      71|      36|     113|      36|     229|     101|           |39  |
|CAP2UW1_00002 |    1308|     631|    3552|    1188|    4192|    2610|           |39  |
|CAP2UW1_00003 |     225|     119|     478|     176|     698|     893|           |39  |
|CAP2UW1_00004 |      64|      39|     117|      63|     250|     235|           |39  |
|CAP2UW1_00005 |      20|       4|      36|      18|      42|      41|           |39  |
|CAP2UW1_00006 |      72|      60|      71|      38|     130|     107|K07473     |39  |

#### RNAseq.data$features
The RNAseq$features 

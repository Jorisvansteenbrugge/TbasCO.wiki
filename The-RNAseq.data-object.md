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
The RNAseq.data$features is by itself another list containint the following objects:

```{r}
> str(RNAseq.data$features)

List of 5
 $ bins                       : int [1:38] 7 8 11 14 15 16 17 19 20 21 ...
 $ sample.columns             : num [1:6] 2 3 4 5 6 7
 $ rank.columns               : int [1:6] 10 11 12 13 14 15
 $ annotation_presence_absence: logi [1:6621, 1:38] TRUE FALSE TRUE FALSE TRUE FALSE ...
  ..- attr(*, "dimnames")=List of 2
  .. ..$ : chr [1:6621] "K15634" "K16305" "K00873" "K15916" ...
  .. ..$ : chr [1:38] "7" "8" "11" "14" ...
 $ annotation.db              :List of 2
  ..$ module.dict                :List of 783
  .. ..$ M00001: chr [1:29] "K15634" "K16305" "K00873" "K15916" ...
  .. ..$ M00002: chr [1:12] "K15634" "K01803" "K00927" "K01834" ...
  .. ..$ M00003: chr [1:20] "K15634" "K01803" "K00927" "K01834" ...
  .. ..$ M00004: chr [1:15] "K13810" "K13937" "K15916" "K07404" ...
  .. .. [list output truncated]
  ..$ all annotations in a module: chr [1:3940] "K15634" "K16305" "K00873" "K15916" ...
```
<link rel="stylesheet" href="custom.css">
<div class="begin-examples"></div>

## Test
Dit is een test

### Layout start
dit links.

```
rechts?
```

<div class="end-examples"></div>
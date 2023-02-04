Below you can find the documentation for all statistical functions in `summarystats`.

The package currently includes the following functionality:

1. [Mean](#Mean)
2. [Trimmed mean](#Trimmed-mean)
3. [Median](#Median)
4. [Mode](#Mode)
5. [Variance](#Variance)
6. [Standard deviation](#Standard-Deviation)
7. [Percentile](#Percentile)
8. [Quartiles](#Quartiles)
9. [Range](#Range)
10. [Interquartile range](#Interquartile-range)
11. [Coefficient of variation](#Coefficient-of-variation)
12. [Median absolute deviation](#Median-absolute-deviation)
13. [Z score](#Z-score)
14. [Correlation coefficient](#Correlation-coefficient)
15. [Harmonic Mean](#Harmonic-Mean)
16. [Standard error](#Standard-error)

###  Mean
The mean (arithmetic mean) is a measure of central tendency of a finite set of numbers: specifically, the sum of the values divided by the number of values. ([Wikipedia](https://en.wikipedia.org/wiki/Mean))

Parameters:
1. `array {Array}` - An array of numbers 

```js
import { getMean } from 'summarystats'
const array =  [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const mean = getMean(array)
```


### Trimmed mean
The trimmed mean is a statistical measure of central tendency, much like the mean and median. It involves the calculation of the mean after discarding given parts of a probability distribution or sample at the high and low end, and typically discarding an equal amount of both. ([Wikipedia](https://en.wikipedia.org/wiki/Truncated_mean))

Parameters:
1. `array {Array}` - An array of numbers 
2. `trim {Number}` - The number of values to remove from each end of the array

**Note**: The array must at least be of length `trim * 2 + 2`

```js
import { getTrimmedMean } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const trimMean = getTrimmedMean(array, 2)
```

### Median

The median is the value separating the higher half from the lower half of a data sample, a population, or a probability distribution. For a data set, it may be thought of as "the middle" value. ([Wikipedia](https://en.wikipedia.org/wiki/Median))

Parameters:
1. `array {Array}` - An array of numbers 

```js
import { getMedian } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const median = getMedian(array, 2)
```


### Mode
### Variance

### Standard deviation

The standard deviation is a measure of the amount of variation or dispersion of a set of values. A low standard deviation indicates that the values tend to be close to the mean of the set, while a high standard deviation indicates that the values are spread out over a wider range. ([Wikipedia](https://en.wikipedia.org/wiki/Standard_deviation))

Parameters:
1. `array {Array}` - An array of numbers 
2. `isSample {Boolean}` - Whether or not the data is a population or sample. Default value is `true`.

 ```js
import { getStandDev } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const std = getStandDev(array)

// To specify that data is population:
const stdPop =  getStandDev(array, false)
```

Alias: `getStandardDeviation`

### Percentile
### Quartiles
### Range
### Interquartile range
### Coefficient of variation
### Median absolute deviation
### Z score
### Correlation coefficient
### Harmonic Mean
### Standard error

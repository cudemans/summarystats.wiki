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

The mode is the value that appears most often in a set of data values. Like the statistical mean and median, the mode is a way of expressing, in a (usually) single number, important information about a random variable or a population. ([Wikipedia](https://en.wikipedia.org/wiki/Mode_(statistics)))


Parameters:
1. `array {Array}` - An array of numbers 
2. `modeType {String}` - Either "multiple" or "single" if array contains more than one mode. Default is "single".

```js
import { getMode } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const mode = getMode(array)

// To specify a multiple return values if these is more than one mode
const mode = getMode(array, 'multiple')

```

### Variance
Variance is the expectation of the squared deviation of a random variable from its population mean or sample mean. Variance is a measure of dispersion, meaning it is a measure of how far a set of numbers is spread out from their average value.([Wikipedia](https://en.wikipedia.org/wiki/Variance))

Parameters:
1. `array {Array}` - An array of numbers 
2. `isSample {Boolean} - Whether or not the data is a population or sample. Default value is `true`.

```js
import { getVariance } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const variance = getVariance(array, 2)

// To specify that data is population:
const variancePop =  getVariance(array, false)
```



### Standard deviation

The standard deviation is a measure of the amount of variation or dispersion of a set of values. A low standard deviation indicates that the values tend to be close to the mean of the set, while a high standard deviation indicates that the values are spread out over a wider range. ([Wikipedia](https://en.wikipedia.org/wiki/Standard_deviation))

Parameters:
1. `array {Array}` - An array of numbers 
2. `isSample {Boolean}` - Whether or not the data is a population or sample. Default value is `true`. In this case degrees of freedom = `n - 1`. When set to false, degrees of freedom = `N` 

 ```js
import { getStandDev } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const std = getStandDev(array)

// To specify that data is population:
const stdPop =  getStandDev(array, false)
```

Alias: `getStandardDeviation`

### Percentile
A k-th percentile is a score below which a given percentage k of scores in its frequency distribution falls (exclusive definition) or a score at or below which a given percentage falls (inclusive definition). ([Wikipedia](https://en.wikipedia.org/wiki/Percentile))

Parameters:
1. `array {Array}` - An array of numbers 
2. `percentile {Number}` - Percentile to calculate

```js
import { getPercentile } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const std = getPercentile(array, 60)
```

### Quartiles
A quartile is a type of quantile which divides the number of data points into four parts, or quarters, of more-or-less equal size. The data must be ordered from smallest to largest to compute quartiles; as such, quartiles are a form of order statistic. )[Wikipedia](https://en.wikipedia.org/wiki/Quartile)

Parameters:
1. `array {Array}` - An array of numbers 

```js
import { getQuartiles } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const std = getQuartiles(array)
```

### Range
The range of a set of data is the difference between the largest and smallest values, the result of subtracting the sample maximum and minimum. It is expressed in the same units as the data.([Wikipedia](https://en.wikipedia.org/wiki/Range_(statistics)))

Parameters:
1. `array {Array}` - An array of numbers 

```js
import { getRange } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const std = getRange(array)
```

### Interquartile range
### Coefficient of variation
### Median absolute deviation
### Z score
### Correlation coefficient
### Harmonic Mean
### Standard error

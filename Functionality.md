Below you can find the documentation for all statistical functions in `summarystats`.

All of the functions below can be imported individually as documented or by importing the `stats` object and calling the statistical functions as methods on this object. For example:

```js
import stats from "summarystats"

const array = [1, 2, 3, 4]

const mean = stats.getMean(array)

```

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
const median = getMedian(array)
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
const sixtyPercentile = getPercentile(array, 60)
```

### Quartiles
A quartile is a type of quantile which divides the number of data points into four parts, or quarters, of more-or-less equal size. The data must be ordered from smallest to largest to compute quartiles; as such, quartiles are a form of order statistic. )[Wikipedia](https://en.wikipedia.org/wiki/Quartile)

Parameters:
1. `array {Array}` - An array of numbers 

```js
import { getQuartiles } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const quartiles = getQuartiles(array)
```

### Range
The range of a set of data is the difference between the largest and smallest values, the result of subtracting the sample maximum and minimum. It is expressed in the same units as the data.([Wikipedia](https://en.wikipedia.org/wiki/Range_(statistics)))

Parameters:
1. `array {Array}` - An array of numbers 

```js
import { getRange } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const range = getRange(array)
```

### Interquartile range
The interquartile range (IQR) is a measure of statistical dispersion, which is the spread of the data. It is defined as the difference between the 75th and 25th percentiles of the data.([Wikipedia](https://en.wikipedia.org/wiki/Interquartile_range))

Parameters:
1. `array {Array}` - An array of numbers 

```js
import { getIQR } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const iqr = getIQR(array)
```

`Alias: getInterQuartileRange`

### Coefficient of variation
The coefficient of variation s a standardised measure of dispersion of a probability distribution or frequency distribution. It is often expressed as a percentage, and is defined as the ratio of the standard deviation to the mean. ([Wikipedia](https://en.wikipedia.org/wiki/Coefficient_of_variation))

Parameters:
1. `array {Array}` - An array of numbers 
2. `isSample {Boolean}` - Whether or not the data is a population or sample. Default value is `true`. In this case degrees of freedom = `n - 1`. When set to false, degrees of freedom = `N` 

```js
import { getCoV } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const cov = getCoV(array)

// If data is population
const popCov = getCoV(array, false)
```

`Alias: getCoefficientOfVariation`

### Median absolute deviation
The median absolute deviation (MAD) of a data set is the average of the absolute deviations from a central point. It is a summary statistic of statistical dispersion or variability. ([Wikipedia](https://en.wikipedia.org/wiki/Average_absolute_deviation))

Parameters:
1. `array {Array}` - An array of numbers 

```js
import { getMAD } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const mad = getMAD(array)
```

`Alias: getMedianAbsoluteDeviation`

### Z score
The z-score is the number of standard deviations by which the value of an observed value value is above or below the mean value of what is being observed or measured. ([Wikipedia](https://en.wikipedia.org/wiki/Standard_score))

Parameters:
1. `value {Number}` -  A value for which to calculate the z-score
2. `array {Array}` - An array of numbers 
3. `isSample (Boolean} - To specify whether data is a sample of population. Default is `true`.

```js
import { getZScore } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const zScore = getZScore(5, array)

// To run calculation on a population
const popZScore = getZScore(5, array, false)
```

### Correlation coefficient
The correlation coefficient is a measure of linear correlation between two sets of data. It is the ratio between the covariance of two variables and the product of their standard deviations; thus, it is essentially a normalised measurement of the covariance, such that the result always has a value between −1 and 1. Currently, this only supports one dimensional data.

Parameters:
1. `array1 {Array}` - An array of numbers 
2. `array2 {Array}` - An array of numbers 

```js
import { getCorrCoeff } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const array2 = [5, 7, 6, 9, 8, 12, 10, 13, 14, 15]
const corrCoeff = getCorrCoeff(array, array2)
```

`Alias: getCorrelationCoefficient`

### Harmonic Mean
The harmonic mean is one of several kinds of average, and in particular, one of the Pythagorean means. It is sometimes appropriate for situations when the average rate is desired. The harmonic mean can be expressed as the reciprocal of the arithmetic mean of the reciprocals of the given set of observations. It can be calculated by dividing the number of observations by the sum of the reciprocals of all the values. For example, the harmonic mean of 1, 4, 4 would be 3 / (1 / 1) + (1 / 4) + (1/ 4). ([Wikipedia](https://en.wikipedia.org/wiki/Harmonic_mean))

Parameters:
1. `array {Array}` - An array of numbers 

```js
import { getHarmonicMean } from 'summarystats'
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
const harMean = getHarmonicMean(array)
```

### Standard error
The standard error (SE) of a statistic (usually an estimate of a parameter) is the standard deviation of its sampling distribution or an estimate of that standard deviation. If the statistic is the sample mean, it is called the standard error of the mean (SEM). ([Wikipedia](https://en.wikipedia.org/wiki/Standard_error))

Parameters:
1. `array {Array}` - An array of numbers 

```js
import { getStandardError } from 'summarystats'
const array = [8, 12, 15, 7, 10, 6, 13]
const standError = getStandardError(array)
```


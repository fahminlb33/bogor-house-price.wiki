**Benford's law**, also known as the **Newcomb–Benford law**, the **law of anomalous numbers**, or the **first-digit law**, is an observation that in many real-life sets of numerical data, the leading digit is likely to be small [1].

In general, we can use this distribution to test whether the first digit of house prices in Bogor is *natural*. The idea is if the house prices are artificially made up or manipulated, the first digit distribution will be deviating from the Benford's distribution.

This method is also usually used to detect fraud in tax return forms, social media analytics, and many other sectors.

You can check the Jupyter Notebook [here](https://github.com/fahminlb33/bogor-house-price/blob/master/notebooks/eda-benford.ipynb).

The Chi-square test revealed that the first digit distribution of the house prices in the dataset follows the Benford's distribution! (p-value=0.9999)

Now we can be sure that the prices are not artificially made up or *inflated*.

## References

1. Arno Berger and Theodore P. Hill, [Benford's Law Strikes Back: No Simple Explanation in Sight for Mathematical Gem](http://digitalcommons.calpoly.edu/cgi/viewcontent.cgi?article=1074&context=rgp_rsr), 2011. Taken from [Wikipedia](https://en.wikipedia.org/wiki/Benford).

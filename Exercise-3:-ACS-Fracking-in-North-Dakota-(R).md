* This exercise was contributed by Ari Lamstein, author of free email course Learn to Map Census Data in R. Sign up for Ari's course here.
* The Census dataset used in this exercise is the American Community Survey. The R package to provide access to the American Community Survey is called "acs" from author Ezra Haber Glenn.
Overview

North Dakota has been being transformed by the fracking boom. North Dakota sits on the Bakken formation which, due to fracking, is now able to be monetized.

In this exercise, you will create two maps which demonstrate North Dakota’s recent demographic changes. The first shows that between 2010 and 2013 North Dakota’s Per Capita Income grew at a rate of 15%, significantly above any other US state. The second one shows that North Dakota’s Median Age decreased by 2%, significantly below any other US state. The following steps describe how to create these maps in R.

## Per Capita Income
Upon completion of this part of the exercise, you will create the following map:
![Per Capita Income](https://cdn.rawgit.com/jmeisel/Census-Data-Science-Workshop/master/Images/Fracking%201.png)

### Install required packages
We’ll use the choroplethr and choroplethrMaps packages to create these maps. To install and load them, type the following from an R console.

#### 1.
`install.packages(c("choroplethr", "choroplethrMaps")`

#### 2.
`library(choroplethr)`

#### 3.
`library(choroplethrMaps)`

### Register for a Census API Key

The data we’ll be mapping comes from the US Census Bureau’s American Community Survey (ACS). To access their API you need an API key, which you can get for free [http://api.census.gov/data/key_signup.html](here). Once you have a key, type the following from an R console:

#### 4.
`library(acs)`

#### 5.
`api.key.install("<your key>")`

### Get the Census Data from the American Community Survey

The ACS began in 2005, but only data from 2010 thru 2013 is available via the API. We can get 2010 and 2013 data by typing the following.  (note:  it may take a minute to pull in all the data with these calls)

#### 6.
`demo_2010 = get_state_demographics(2010)`
#### 7.
`demo_2013 = get_state_demographics(2013)`
To see the values that are available, look at the column names:
#### 8.
`colnames(demo_2013)`
You should see the following result:
[1] "region" "total_population" "percent_white" "percent_black"   
[5] "percent_asian" "percent_hispanic" "per_capita_income"  
[8] "median_rent"  "median_age"
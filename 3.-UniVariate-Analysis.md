**Understanding the characteristics of single variable**
* Analysed based on
  * Central Tendency (Mean, Median Mode)
  * Dispersion (Variance, Standard Deviation, Range, Quartiles ,Co-efficient of Variation)



* Samples

#install.packages("car",repo="http://cran.rstudio.com")
#install.packages("Hmisc",repo="http://cran.rstudio.com")
#install.packages("pastecs",repo="http://cran.rstudio.com")
#install.packages("MASS",repo="http://cran.rstudio.com")



head(CO2)

#**Central tendency**

mean(CO2$conc)

median(CO2$conc)

mode(CO2$conc)


#**Dispersion**
sd(CO2$conc)
var(CO2$conc)
quantile(CO2$conc)


#**All in one**
summary(CO2$conc)

#or
library(Hmisc)
describe(CO2$conc)

#or
pastecs :: stat.desc(Prestige)

#or
data(Cars93,package = "MASS")
pastecs :: stat.desc(Cars93$Price)

mean(Cars93$Price)

#coef
sd(Cars93$Price)/mean(Cars93$Price)


















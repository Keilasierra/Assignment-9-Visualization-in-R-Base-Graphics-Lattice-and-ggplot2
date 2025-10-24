# Assignment-9-Visualization-in-R-Base-Graphics-Lattice-and-ggplot2
https://keilasierra4.wordpress.com/2025/10/24/assignment-9-visualization-in-r-base-graphics-lattice-and-ggplot2/

# load packages
library(ggplot2)
library(lattice)
library(AER)

# load the dataset from Rdatasets
data("Affairs", package = "AER")
head(Affairs)

# Base R plots
# simple scatter
plot(Affairs$yearsmarried, Affairs$affairs,
     main = "Base: Affairs vs Years Married",
     xlab = "Years Married", ylab = "Number of Affairs")

# histogram
hist(Affairs$age,
     main = "Base: Age Distribution",
     xlab = "Age")

# Lattice plots
# scatter by gender
xyplot(affairs ~ yearsmarried | gender,
       data = Affairs,
       main = "Lattice: Affairs vs Years Married by Gender",
       xlab = "Years Married", ylab = "Number of Affairs")

# boxplot affairs involving people with kids
bwplot(affairs ~ children,
       data = Affairs,
       main = "Lattice: Affairs by Having Kids",
       xlab = "Has Kids", ylab = "Number of Affairs")

# ggplot2 plots
# scatter with line
ggplot(Affairs, aes(x = yearsmarried, y = affairs, color = gender)) +
  geom_point() +
  geom_smooth(method = "lm") +
  labs(title = "ggplot2: Affairs vs Years Married", x = "Years Married", y = "Number of Affairs")

# histogram by having kids
ggplot(Affairs, aes(x = age)) +
  geom_histogram(binwidth = 5, fill = "lightblue", color = "black") +
  facet_wrap(~ children) +
  labs(title = "ggplot2: Age by Having Kids", x = "Age", y = "Count")


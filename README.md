# Data-Wrangling


###########################################################
###########################################################

              ##### Project 1 ######

## Data Manipulation with dplyr in R

###########################################################

###########################################################
## Task One: Getting Started & About tidyverse
## In this task, you will understand what the tidyverse package 
## does and install the required packages for this project
###########################################################

## 1.1: Install the dplyr package
install.packages("dplyr")
library("dplyr")

## 1.2: Install the gapminder package from the packages tab

install.packages("gapminder")
###########################################################
## Task Two: Import packages & dataset 
## In this task, we will load the required package and dataset
## into the R workspace. Also, we will explore the dataset
###########################################################

## 2.1: Load the dplyr package

library("dplyr")
## 2.2: Load the gapminder package

library(gapminder)
## 2.3: Look at the gapminder dataset

gapminder
print(gapminder,n=35)

## 2.4: Check the structure of the dataset
glimpse(gapminder)

## This will give the same result
str(gapminder)

###########################################################
## Task Three: The Select Verb
## In this task, you will learn how to use the select verb
## to retrieve columns of the dataset
###########################################################

## 3.1: Select the country and continent columns
gapminder%>%
  select(country,continent)

## 3.2: Store the result of 3.1 in a variable called country_con

country_con <- gapminder%>%
  select(country,continent)


## 3.3: Print out the variable
 print(country_con)
 
###########################################################
## Task Four: The Filter Verb
## In this task, you will learn how to use the filter verb
## to retrieve rows of columns of the dataset
###########################################################

## 4.1: Filter the gapminder dataset for the year 1962
gapminder%>%
   filter(year==1962)

## 4.2: Filter for China in 2002

 gapminder%>%
   filter(country =="China", year==2002)
 

###########################################################
## Task Five: The Arrange Verb
## In this task, you will learn how to use the arrange verb
## to sort the result of a column
###########################################################

## 5.1: Sort in ascending order of lifeExp
gapminder %>% 
   arrange(lifeExp)
 

## 5.2: Sort in descending order of lifeExp and 
## select the top fifteen
gapminder %>% 
  arrange(desc(lifeExp)) %>%
slice(1:15)

#% 5.3: Filter for the year 1962, 
## then arrange in descending order of population
gapminder %>%
  filter(year==1962) %>% arrange(desc(pop))%>%
  print(n=35)


###########################################################
## Task Six: The Mutate Verb
## In this task, you will learn how to use the mutate verb
## to change or add columns in the dataset
###########################################################

## 6.1: Use mutate to change lifeExp to be in months

gapminder %>%
  mutate(lifeExp - 12 * lifeExp)
## 6.2: Use mutate to create a new column called lifeExpMonths

gapminder %>%
  mutate(lifeExpMonths = 12 * lifeExp)


## 6.3: Filter, mutate, and arrange the gapminder dataset
## Retrieve the life expectancy in months for the year 2007.
## Store the result in a new column called lifeExpMonths
## Sort the result in descending order

gapminder%>%
  filter(year==2007)%>%
  mutate(lifeExpMonths =12 * lifeExp) %>%
  arrange(desc(lifeExpMonths))

###########################################################
## Task Seven: The Summarize Verb
## In this task, you will learn how to use the summarize verb
## to summarize a column into one single value
###########################################################

## 7.1: Summarize to find the median life expectancy
gapminder%>%
  summarise(MedianlifeExpec = median(lifeExp))

## 7.2: Filter for 1962 then summarize the median life expectancy
gapminder%>%
  filter(year==1962)%>%
  summarise(MedianlifeExpec = median(lifeExp))
  
  
## 7.3: Filter for 1962 then summarize the median life expectancy 
## and the maximum GDP per capita

gapminder%>%
  filter(year==1962)%>%
 summarise(medianlieExpec = median(lifeExp),maxDPpercap = max(gdpPercap))


###########################################################
## Task Eight: The group_by verb
## In this task, you will learn how to use the group_by verb
## to group by column(s) in the dataset
###########################################################

## 8.1: Find median life expectancy and maximum GDP per capita in each year
gapminder%>%
  group_by(year)%>%
  summarise(medianlieExpec = median(lifeExp),maxDPpercap = max(gdpPercap))

## 8.2: Find median life expectancy and maximum GDP per 
## capita in each continent in 1962

gapminder%>% 
  filter(year==1962)%>%
  group_by(continent)%>%
  summarise(medianlieExpec = median(lifeExp),maxDPpercap = max(gdpPercap))

## 8.3: Find median life expectancy and maximum GDP per capita
## in each continent/year combination
data <- gapminder%>% 
  group_by(continent, year)%>%
  summarise(medianlieExpec = median(lifeExp),maxDPpercap = max(gdpPercap))
View(data)


                   ############################################################
                   ############################################################

                                      ##### Project 2 ######

         ## Data Manipulation with tidyr in R

## Task One: Getting Started
## In this task, you will install and import the required 
## packages for this project.
###########################################################

## Install the required package
install.packages(c("tidyverse","readxl"))

## Load the tidyverse package into the R workspace
library(tidyverse)

## Load the readxl library to read in the xlsx file
library(readxl)

## Set working directory
getwd()

###########################################################
## Task Two: Pivot longer
## In this task, you will learn to use the pivot_longer() 
## function to make sure each variable is stored in a column
###########################################################

## Let's get an idea of the arguments the function contains
?pivot_longer

## Let's create a sample data
table1 <- tibble(
  country = c("A", "B", "C"),
  `1999` = c("0.7K", "37K", "212K"),
  `2000` = c("2K", "80K", "213K")
)

## Print the data
table1

## Use pivot_longer to reshape the data

table1%>%
  pivot_longer(c(`1999`,`2000`))
## Pivot on all the other columns except the country column
table1%>%
pivot_longer(-country)

## Overwrite its name with year 
## The value column should be named n_cases
table1%>%
  pivot_longer(-country,names_to = "year", values_to = "n_cases")

 ##using the gather function: 
table1 %>% 
  gather(-country, key = 'year', value = 'n_cases')

## Read the documentation of gather
?gather

###########################################################
## Task Three: Pivot wider
## In this task, you will learn to use the pivot_wider() 
## function to make sure each variable is stored in a column
###########################################################

## Let's get an idea of the arguments the function contains
?pivot_wider

## Read in the planet-data.csv using the read_csv() function
planet_dt <- read.csv("planet-data.csv")


## Print the first six rows of the data using the head() function
head (planet_dt)

## Change this long data to wide form
## Give each planet variable its own column
planet_dt%>%
  pivot_wider(planet, names_from = "metric", values_from = "value")

## Quick note about spread()
?spread

###########################################################
## Task Four: (Optional) Practice Activity
## In this task, you will take a pause and practice. You want to
## know the number of nuclear bombs for each country
###########################################################

## Read in nukes.csv into R
nukes_df <- read_csv("nukes.csv")

## Print the first 5 rows and all columns
nukes_df %>% 
  print(n = 5, width = Inf)

## Pivot all columns except for year to a longer format.

nukes_df %>% 
  pivot_longer(-year) 
## Overwrite the names of the two new columns
## The name column should be named country
## The value column should be named n_bombs

nukes_df %>% 
  pivot_longer(-year, names_to = "country", values_to = "n_bomb")

###########################################################
## Task Five: Plot the long data
## In this task, you will take a pause and practice
###########################################################

## Replace the NA values in the n_bombs column 
## with integer zero values (0L).
nukes_df %>% 
  pivot_longer(-year, names_to = "country", values_to = "n_bombs")

## Plot the number of bombs per country over time
## Create a line plot where the number of bombs dropped 
## per country is plotted over time. Use country to color the lines.


###########################################################
## Task Six: Unstack data
## In this task, you will learn how to unstack data
###########################################################

## Load the PlantGrowth data
data("PlantGrowth")

## Print the data
PlantGrowth

## Split this data into the different treatment groups
unstack(PlantGrowth)

## Load the diets.csv data set using read_csv()
diet <-read.csv("diets.csv")

## Explore the data using 
## head() and tail() functions
 head (diet)
 tail(diet)

## Unstack the data
unstack(diet)

## The solution
diet.data <- unstack(diet,DIET~WTLOSS)

## Check the first 5 rows of the new data
head(diet.data, n=5)

###########################################################
## Task Seven: (Optional) Practice Assessment
## In this task, you will take a pause and answer some 
## questions to test your knowledge
###########################################################

## Question 1:
## As an R user with an understanding of the tidyr package. 
## You have been tasked to replace the missing values in 
## the cty (city miles per gallon) column of the mpg 
## data set with the value 5. Write a code to achieve this task.
mpg%>%replace_na(list(city=5L))

## Question 2:
## Peter is an beginner R user who just started learning about 
## tidying data in R. He has a data set with two columns; 
## age and gender (Male and Female) of participants in a survey. 
## He desires to create two columns where each column contains 
## the ages of the two genders in this dataset. He read about the unstack function. 
## However, the unstack function is not working as it should. 
## What do you suggest should be done to the unstack function to make it work? 
## And how should the argument be specified?

###########################################################
## Task Eight: Separate rows
## In this task, you will learn to use separate_rows()
## to make sure each observation is stored in a row
###########################################################

## Let's get an idea of the arguments the function contains
?separate_rows

## Import the netflix_data.csv using the read_csv() function
## Save it as net_data
net_data<-read.csv("netflix_data.csv")

## Print the first six rows of the data using the head() function
head(net_data,n=6)
## Separate the actors in the cast column over multiple rows

net_data%>%
  separate_rows(cast, sep = ",")
## Find which six actors have the most appearances

net_data%>%
  separate_rows(cast, sep = ",") %>%
  rename(actors=cast) %>%
  count(actors,sort= TRUE) %>%
  head()
  
###########################################################
## Task Nine: Separate & Unite
## In this task, you will use separate() to 
## make sure each cell contains a single value and
## unite to merge columns by a delimiter
###########################################################

## Let's get an idea of the arguments the function contains
?separate

## Read the movies_duration.csv using the read_csv() function
movies_data <- read.csv("movies_duration.csv")

## Print the first six rows of the data using the head() function
head(movies_data)

## Split the duration column into value and unit columns
movies_data %>% 
  separate(duration, into = c("value","unit"), sep = " ", convert = TRUE)

## Find the average duration for each type and unit
movies_data %>% 
  separate(duration, into = c("value","unit"), sep = " ", convert = TRUE) %>%
  group_by(type,unit) %>%
  summarize(meanduration = mean(value))

## Join the title and type columns using sep = ' - '
movies_data %>% 
  unite(titletype, title , type ,sep = "-")

###########################################################
## Task Ten: (Optional) Practice Activity
## In this task, you will take a pause and practice. You want to
## get a count of movies per director
###########################################################

## Load the netflix_directors.csv data using read_csv()
director_df <- read.csv("netflix_directors.csv")

## Print director_df to see what string 
director_df
## separates directors in th director column.
director_df %>%
  separate(director, into = "directors")

## Spread the values in the director column over separate rows.

director_df %>%
  separate_rows(director ,sep = ",")

## Spread the director column over separate rows
## Count the number of movies per director

director_df%>%
  separate_rows(director ,sep = ",")%>%
count(director, sort =  TRUE)

## Drop rows with NA values in the director column using drop_na()
## and recount the number of movies per director

director_df%>%
  drop_na(director)%>%
  separate_rows(director ,sep = ",")%>%
  count(director, sort =  TRUE)

###########################################################
## Task Eleven: Separate rows & Separate
## In this task, you will learn how to combine the 
## separate_rows() and separate() functions to tidy data
###########################################################

## Load and print the drink.xlsx data using read_excel()
drink_df <- read_excel("drink.xlsx")
install.packages("readxl")
library(readxl)
drink_df

## Separate the ingredients column over rows
drink_df %>%
  separate_rows(ingredients, sep = "; ")

## Separate the ingredients into three columns
## ingredient, quantity, and unit
drink_df %>% 
  separate_rows(ingredients, sep = "; ") %>%
  separate(ingredients ,into = c("ingredient", "quantity", "unit") ,
           sep = " " , convert = TRUE)

## Separate the ingredients over rows
## Separate ingredients into three columns
## Group by ingredient and unit
## Calculate the total quantity of each ingredient
drink_df %>% 
  separate_rows(ingredients, sep = "; ") %>%
  separate(ingredients ,into = c("ingredient", "quantity", "unit") ,
           sep = " " , convert = TRUE) %>%
  group_by(ingredient,unit) %>%
  summarize(totalquantity= sum(quantity))

write.csv(drink_df,"clean.drink.csv" )

###########################################################
## Task Twelve: Wrap up
## In this task, we will wrap up this project by looking at 
## how to create nice visuals of our tidy data.
###########################################################

## Recall the wide data from task three
planet_df <- read.csv("planet-data.csv")

planet_df %>% 
  pivot_wider(planet, names_from = "metric", values_from = "value") 

## Plot the distance to the sun and temperature
## Plot planet temperature (y-axis) over distance to sun (x-axis)
planet_df %>% 
  pivot_wider(planet, names_from = "metric", values_from = "value") %>% 
  ggplot(aes(x = distance_to_sun, y = temperature)) +
  geom_point(aes(size = diameter)) +
  geom_text(aes(label = planet), vjust = -1) +
  labs(x = "Distance to sun (million km)", 
       y = "Mean temperature (Celsius)") +
  theme(legend.position = "none")

###########################################################
## Task Thirteen: (Optional) Portfolio Activity
## In this task, you will get to work on a portfolio activity
## all on your own. Try your hands on this activity.
###########################################################

## Read and print the planet_wide.csv data

planet_w = read.csv("planet_wide.csv")

planet_w

## Tidy the data set            ## Create the plot             
planet_w %>%
  pivot_longer(- "metric") %>%
  pivot_wider(names_from = "metric", values_from = "value" ) %>% 
  ggplot(aes(x = distance_from_sun, y = gravity)) +
  geom_point(aes(size = diameter)) +
  geom_text(aes(label = name), vjust = -1) +
  labs(x = "Distance from sun (million km)", 
       y = "Gravity (N/kg )") +
  theme(legend.position = "none")


#################################################################
##-------------------------------------------------------------##
## THANK YOU FOR LEARNING WITH ME
##-------------------------------------------------------------##
#################################################################

## Source:
https://www.coursera.org/projects/data-manipulation-with-dplyr-in-r
https://www.coursera.org/projects/tidy-messy-data-using-tidyr-in-r

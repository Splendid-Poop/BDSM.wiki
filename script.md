setwd("~/BDS")
#### dont need
install.packages("xlsx")
install.packages("rJava")
library(rJava)
library(xlsx)
poop <- read.xlsx("poo.xlsx", sheetName="")
##### dont need
install.packages("XLConnect")
library(XLConnect)
install.packages("XLConnectJars")
library(XLConnectJars)
poo <- readWorksheet(loadWorkbook("poo.xlsx"), sheet=14)
#### use readxl package
install.packages("readxl")
library(readxl)
install.packages("Rcpp")
library(Rcpp)
path <- system.file("Copy of poo.xlsx", package = "readxl")
lapply(excel_sheets(path), read_excel, path = path)

###Read individual sheets in using read_excel

sheet1 <- read_excel("Copy of poo.xlsx", sheet = 1, col_names = FALSE, col_types = NULL, skip = 1)
sheet2 <- read_excel("Copy of poo.xlsx", sheet = 2, col_names = FALSE, col_types = NULL, skip = 1)
sheet3 <- read_excel("Copy of poo.xlsx", sheet = 3, col_names = FALSE, col_types = NULL, skip = 0)
sheet4 <- read_excel("Copy of poo.xlsx", sheet = 4, col_names = FALSE, col_types = NULL, skip = 0)
sheet5 <- read_excel("Copy of poo.xlsx", sheet = 5, col_names = FALSE, col_types = NULL, skip = 0)
sheet6 <- read_excel("Copy of poo.xlsx", sheet = 6, col_names = FALSE, col_types = NULL, skip = 0)
sheet7 <- read_excel("Copy of poo.xlsx", sheet = 7, col_names = FALSE, col_types = NULL, skip = 0)
sheet8 <- read_excel("Copy of poo.xlsx", sheet = 8, col_names = FALSE, col_types = NULL, skip = 0)
sheet9 <- read_excel("Copy of poo.xlsx", sheet = 9, col_names = FALSE, col_types = NULL, skip = 0)
sheet10 <- read_excel("Copy of poo.xlsx", sheet = 10, col_names = FALSE, col_types = NULL, skip = 0)
sheet11 <- read_excel("Copy of poo.xlsx", sheet = 11, col_names = FALSE, col_types = NULL, skip = 0)
sheet12 <- read_excel("Copy of poo.xlsx", sheet = 12, col_names = FALSE, col_types = NULL, skip = 0)
sheet13 <- read_excel("Copy of poo.xlsx", sheet = 13, col_names = FALSE, col_types = NULL, skip = 0)
sheet14 <- read_excel("Copy of poo.xlsx", sheet = 14, col_names = FALSE, col_types = NULL, skip = 0)



### Bind individual sheets into one dataset

data <- rbind(sheet1, sheet2, sheet3, sheet4, sheet5, sheet6, sheet7, sheet8, sheet9, sheet10, sheet11, sheet12, sheet13, sheet14)

### Changed column names 

colnames(data) <- c("ID", "Species", "Location", "Age", "Number", "Length", "Diameter", "Taper", "TI", "Mass", "d13C", "d15N", "CN", "Ropey", "Segmented", "Flat", "Scrape")

### trying to make a factor of year/date 

as.factor(data$ID, *ANNU*, *YLMC*)


### 

as.logical(data$Ropey)

str(data)
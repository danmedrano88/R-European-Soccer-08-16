# Project Title:
# R-European-Soccer-2008-2016 Project Plan and Project Report (CR7 vs LM10).
Data Visualisation Project. 
Part of my Data Science and Data Analysis Portfolio.

# Description
This project is divided into 2 parts. 

The first part is the Project Plan. It involves the scope of the data sources, project plan  with overall, intermediate and elementary questions to be solved in the project report, data preparation, data exploration and the references used to write the report.

The second part is the Project Report. It has a visualisation dashboard, visualisation results from 3 points of view, at leagues level, at leagues and teams, and at players levels. At the players level, there is a novel comparisson that I have not seen before anywhere, of Cristiano Ronaldo and Lionel Messi at same ages, using just one graph. Although this is done using FIFA videogame metrics, those stats can have changes over the years as is a game, yet the analysis is still interesting to do and visualise. The writting is minimal as I let the images do the talking.

# Installation
This project requires the following R packages:
tidyverse
dplyr
ggplot2
RSQLite
DBI
lubridate
scales
vtable
tidyr
gridExtra
GGally
lubridate
hrbrthemes
viridis
cowplot
showtext


# Usage
A) Run the notebook in Kaggle as is.
B) For Google Colab or R Studio install the packages and downloading the file "database.sqlite" from https://www.kaggle.com/datasets/hugomathien/soccer
and uncomment "# con <- dbConnect(SQLite(), dbname = "database.sqlite")"
(Assuming you have the working directory where the file is or uploaded in Colab).

# License
This project is licensed under the MIT License
Constructive feedback and comments are welcome at dan_medrano@hotmail.com. 

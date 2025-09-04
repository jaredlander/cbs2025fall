# Class

- [Introduction to Programming in R](#introduction-to-programming-in-r)
  - [Setup](#setup)
  - [Project Structure](#project-structure)
    - [Git](#git)
    - [Docker](#docker)
    - [Codespaces](#codespaces)
    - [RStudio Cloud](#rstudio-cloud)
  - [Instructor Bio](#instructor-bio)

<!-- README.md is generated from README.Rmd. Please edit that file -->

# Introduction to Programming in R

<!-- badges: start -->

<!-- badges: end -->

Welcome to Introduction to Programming in R at [Columbia Business School](https://academics.business.columbia.edu/phd/academics/dro). This repo has information to properly setup your environment.

## Setup

For this course you need a recent version of R. Anything greater than 4.1 is good but 4.5.1 is even better. I also highly recommend using your IDE/code editor of choice. Most people use either [RStudio](https://www.rstudio.com/products/rstudio/) or [VS Code](https://code.visualstudio.com/) with [R Language Extensions](https://code.visualstudio.com/docs/languages/r).

After you have R and your favorite editor installed, you should install the packages needed for this class with the following line of code. You can copy and paste it into the R console.

<div class="wrapMe sourceCode r">

<pre class='chroma'>
<span><span class='nf'><a href='https://rdrr.io/r/utils/install.packages.html'>install.packages</a></span><span class='o'>(</span><span class='nf'><a href='https://rdrr.io/r/base/c.html'>c</a></span><span class='o'>(</span><span class='s'>'here'</span>, <span class='s'>'markdown'</span>, <span class='s'>'rmarkdown'</span>, <span class='s'>'knitr'</span>, <span class='s'>'tidyverse'</span>, <span class='s'>'ggthemes'</span>, <span class='s'>'ggridges'</span>, <span class='s'>'tidymodels'</span>, <span class='s'>'coefplot'</span>, <span class='s'>'glmnet'</span>, <span class='s'>'xgboost'</span>, <span class='s'>'vip'</span>, <span class='s'>'DiagrammeR'</span>, <span class='s'>'here'</span>, <span class='s'>'DBI'</span>, <span class='s'>'themis'</span>, <span class='s'>'vetiver'</span>, <span class='s'>'fable'</span>, <span class='s'>'tsibble'</span>, <span class='s'>'echarts4r'</span>, <span class='s'>'leaflet'</span>, <span class='s'>'leafgl'</span>, <span class='s'>'leafem'</span>, <span class='s'>'tictoc'</span>, <span class='s'>'nycflights13'</span>, <span class='s'>'WDI'</span>, <span class='s'>'xml2'</span>, <span class='s'>'downlit'</span>, <span class='s'>'Ecdat'</span>, <span class='s'>'ellmer'</span>, <span class='s'>'mcptools'</span><span class='o'>)</span><span class='o'>)</span></span></pre>

</div>

## Project Structure

To make your life easier, you should have a folder for just this class, you could call it `r_class`. The structure should looke like this.

    .
    ├── assignment-templates
    │   └── assignment-templates.md
    ├── cbs2025fall.Rproj
    ├── code
    │   └── code.md
    └── data
        └── data.md

All the code you write will go in the `code` folder within this folder. And all of the data files will go in the `data` folder.

You can either create it yourself or follow one (**and only one**) of the methods below.

### Git

If you are comfortable with git, you can clone this repo and the project structure will be all set for you.

``` sh
git clone https://github.com/jaredlander/cbs2025 |> fall.git
```

This includes the [renv](https://rstudio.github.io/renv/) lock file, so you can install all the packages with the following R code.

<pre class='chroma'>
<span><span class='nf'>renv</span><span class='nf'>::</span><span class='nf'><a href='https://rstudio.github.io/renv/reference/restore.html'>restore</a></span><span class='o'>(</span>repos<span class='o'>=</span><span class='nf'><a href='https://rdrr.io/r/base/c.html'>c</a></span><span class='o'>(</span><span class='s'>'https://torch-cdn.mlverse.org/packages/cu118/0.13.0'</span>, <span class='s'>'https://packagemanager.posit.co/cran/latest'</span><span class='o'>)</span><span class='o'>)</span></span></pre>

### Docker

If you are having trouble installing R or the packages, but are comfortable with Docker, you can pull the Docker image using the following command in your terminal.

``` sh
docker pull jaredlander/r-ml:cpu-4.4.1
```

You can run the container with the following command which will also mount a folder as a volume for you to use.

``` sh
docker run -it --rm --name rstudio_ml -e PASSWORD=password -e ROOT=true -p 8787:8787 -v $PWD/workshop:/home/rstudio/workshop jaredlander/r-ml:cpu-4.4.1
```

Then if you visit port 8787 at the URL for your machine (likely <http://localhost:8787>) then enter rstudio/password for your credentials, you will have an RStudio interface.

All of the needed R packages will already be installed.

### Codespaces

The Docker image should work natively in [GitHub Codespaces](https://github.com/features/codespaces) so you can run a remote instance of VS Code with all the packages ready to go. You can theoretically even launch RStudio from within the VS Code instance, though I haven’t figured that out yet.

To launch Codespaces, first click the green `Code` button at the top of this page.

![Green Code Button](images/github-code-button.png)

Then click where it says `Codespaces` then the green `Create codespaces on main` button.

![Green Codespaces Button](images/github-codespaces-button.png)

This will open an instance of VS Code in the browser that will give you R, all the packages and even the code we write during this workshop. You can even attach to this image from VS Code on your own computer.

Be sure to stop the codespace when you are done so you do not get charged.

### RStudio Cloud

If you are still having trouble setting up the project and getting everything installed, sign up for an [RStudio.cloud](https://rstudio.cloud/) account,.

## Instructor Bio

Jared P. Lander is Chief Data Scientist of [Lander Analytics](https://www.landeranalytics.com), the Organizer of the [New York Open Statistical Programming Meetup](https://www.nyhackr.org) and the [New York R](https://rstats.ai/nyc) and [R in Government](https://rstats.ai/gov) Conferences, an Adjunct Professor at [Columbia Business School](https://business.columbia.edu/). With a masters from [Columbia University](https://www.columbia.edu) in statistics and a bachelors from [Muhlenberg College](https://www.muhlenberg.edu) in mathematics, he has experience in both academic research and industry. He is the author of [R for Everyone](https://amzn.to/4e1Q6HI) (now in its second edition), a book about R Programming geared toward Data Scientists and Non-Statisticians alike and a Series Editor for his publisher, Pearson. Additionally, he is an [R Consortium Board Member](https://www.r-consortium.org/). Very active in the data community, Jared is a frequent speaker at conferences, universities and meetups around the world. His writings on statistics can be found at [jaredlander.com](https://jaredlander.com) and his work has been featured in publications such as [Forbes](https://www.forbes.com/sites/prishe/2017/03/07/reflections-from-the-2017-mit-sports-analytics-conference/#1a95a3473f75) and the [Wall Street Journal](https://www.wsj.com/articles/a-data-scientist-dissects-the-2016-nfl-draft-1461793878).

# Installation

## Before installing
The TMC addin requires RStudio to be version 1.1.67 or newer in order to work. To check which version of RStudio you have installed, click Help -> About RStudio. If your version is older than 1.1.67, you need to install a newer version of RStudio. The newer versions of RStudio can be found at RStudio's [website](https://www.rstudio.com/products/rstudio/download/preview/).


## Installing the addin
1. Install the devtools package by running the command `install.packages("devtools")` on the console.

2. Install the TMC R test runner required by the TMC addin by running the command `devtools::install_github("RTMC/tmc-r-tester/tmcRtestrunner")` on the console.

3. Finally, install the addin itself by running the command `devtools::install_github("RTMC/tmc-rstudio/tmcrstudioaddin")` on the console.

4. After restarting RStudio, the addin should be available at the Addins dropdown menu in RStudio.


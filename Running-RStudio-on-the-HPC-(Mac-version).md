## <a name="running-rstudio-on-hpc"></a>Running RStudio on the HPC

1. Make sure X11 is installed on your Macbook. Download [here](https://www.xquartz.org/). 

2. Download RStudio zipped file on your HPC. Download [here](https://www.rstudio.com/products/rstudio/download/). 

<img src="http://drive.google.com/uc?export=view&id=1cy22jAY5DOIgC_7Twu0OYnflJj8QTfaY" alt="RStudio">

3. Login your HPC account with X11 enabled. 

   `$ ssh -X yourname@hpc-login3.usc.edu`

3. Transfer the zipped RStudio file under your HPC directory and unzip it. 

   `$ tar xvf rstudio-1.1.456-x86_64-fedora.tar.gz`

4. Request a single node to start your work. This example code only applies if you are under conti partition. 

   `$ salloc --partition=conti --account=lc_dvc --time=01:00:00` 

5. Source R by 

   `$ source /usr/usc/R/3.5.0/setup.sh` 

   or use the default R version 

   `$ source /usr/usc/R/default/setup.sh`

6. The last step is to open RStudio 

   `$ /home/pmd-01/yourname/rstudio_folder/bin/./rstudio >/dev/null 2>&1`

7. You are good to go. Enjoy! 



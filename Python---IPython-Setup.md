## Setting Up Python
### on D61.1 Machines
Python is already installed, but needs additionally the ```protobuf``` and ```pandas``` packages to communicate with KNIME. These can be installed by typing the following lines on the command line (create a new terminal)
```{bash}
pip install pandas
pip install protobuf
```

### On your local machine
You can use an existing python installation if you prefer, but the easiest approach is installing the Anaconda python distribution from Continuum Analystics (https://store.continuum.io/cshop/anaconda/). This has many of the needed packages but is missing protobuf which you can install using the following command
```
pip install protobuf
```
You will also need to adjust the path so KNIME finds your anaconda python which on my Mac (Windows will be in a different path) is  ```/Users/$USERNAME/anaconda/bin/python``` (replace ```$USERNAME``` with your username or manually find it by typing ```which python``` in a new command window
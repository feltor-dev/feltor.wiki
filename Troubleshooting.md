
### How to install jsoncpp?
Go to the place where you want to download the library and 
 ```sh
 $ git clone https://github.com/open-source-parsers/jsoncpp 
 $ cd jsoncpp
 $ git checkout 0.10.6 -b 0.10.6 #the -b is to avoid being in a detached head state
 $ python amalgate.py # make a single header file
 $ cmake .
 $ make 
 $ cd ~/include/
 $ ln -s path/to/jsoncpp/include/json # this last step is to make feltor work in the default configuration

```

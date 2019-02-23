
# INSTALLATION INSTRUCTIONS:

1. Install CCP4 version 7.0.056 or upper (http://www.ccp4.ac.uk/download/). Take note of the installation path (you'll have to choose one).

2. Install the plug-in in scipion.

   a) Stable version
   ```
   scipion installp -p scipion-em-ccp4
   ```
   b) Developer's version
   * download repository 
   ```
    git clone https://github.com/scipion-em/scipion-em-ccp4.git
   ```
   * install 
   ```
    scipion installp -p path_to_scipion-em-ccp4 --devel
   ```

3. Either: (a) add the installation path in the variable `CCP4_HOME` to `~/.config/scipion/scipion.conf` :
   ```
   CCP4_HOME=/your/installation/path
   ```
   or (b) edit the file 

```
scipion-em-ccp4/ccp4/constants.py
```

and modify the variable CCP4_HOME_DEFAULT
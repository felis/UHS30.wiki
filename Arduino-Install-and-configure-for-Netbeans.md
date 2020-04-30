Set up project tree by typing in the following:
```
mkdir -p ~/NetBeansProjects/UHS30_MASTER
```
Clone the repository:
```
(cd ~/NetBeansProjects/UHS30_MASTER && git clone --recursive git@github.com:felis/UHS30.git)
```
Point to the master clone:
```
(cd ~/NetBeansProjects && ln -s UHS30_MASTER/UHS30 UHS30)
```
Point to the libraries, so Arduino can see them.
```
mkdir -p ~/Arduino/libraries && (cd ~/Arduino/libraries && ln -s ~/NetBeansProjects/UHS30/libraries/UHS_host UHS_host && ln -s ~/NetBeansProjects/UHS30/libraries/dyn_SWI dyn_SWI && ln -s ~/NetBeansProjects/UHS30/libraries/UHS_FS UHS_FS && ln -s ~/NetBeansProjects/UHS30/libraries/RTClib RTClib && ln -s ~/NetBeansProjects/UHS30/libraries/UHS_ByteBuffer UHS_ByteBuffer && ln -s ~/NetBeansProjects/UHS30/libraries/ISR_safe_memoryISR_safe_memory ISR_safe_memory )
```
install [Arduino_Make](https://github.com/xxxajk/Arduino_Make)
```
mkdir -p ~/Arduino/hardware && (cd ~/Arduino && git clone git@github.com:xxxajk/Arduino_Make.git)
```
Download the [Netbeans IDE with C/C++](https://netbeans.org/downloads/) and install it.

Import Netbeans settings file nbsettings.zip:

- Tools-->Options, Select C/C++ tab
- At the bottom left click Import button, Browse to ```~/NetBeansProjects/UHS30/```
- Select nbsettings.zip, click OK.

Open the UHS30 project in ~/NetbeansProjects/UHS30 and make sure everything looks OK, the project opens, and you have a project tree. **Do not run make on the main Makefile**... It will end up doing a make for every single example. **Choose one example, and click on the Makefile in the example's directory with the right mouse button instead.**

Once this is verified working, you can move on to making a clone of your repository, then attach to it instead of the master, so that you can push contributions.

```
mkdir -p ~/NetBeansProjects/UHS30_FORK
(cd ~/NetbeansProjects/UHS30_FORK && git clone --recursive git@github.com:<yourAccount>/UHS30.git)
```
Flipping to your fork is easy to do:
```
(cd ~/NetbeansProjects && rm -f UHS30 && ln -s UHS30_FORK/UHS30 UHS30)
```
Open this project in Netbeans as before, and hack away!

# Changing active repository
To flip to master:
```
(cd ~/NetbeansProjects && rm -f UHS30 && ln -s UHS30_MASTER/UHS30 UHS30)
```
To flip to your fork:
```
(cd ~/NetbeansProjects && rm -f UHS30 && ln -s UHS30_FORK/UHS30 UHS30)
```

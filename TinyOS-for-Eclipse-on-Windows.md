# TinyOS for Eclipse (Windows)

It is assumed that you have followed the steps and installed TinyOS in your computer as shown in https://github.com/pillforge/tinyos/wiki/Install-on-windows. This document is for whom wants to compile TinyOS in Eclipse in Windows. Be sure that all the programs you install are 32 bits. There are some known issues related to compiling 32 bit cygwin from 64 bit eclipse, so that I decided to use only 32 bit programs.

1. Be sure that 32 bit java was installed in your computer. To check, go to your windows control panel and if you see java icon, double click on it and check 32 bit java is enabled or not.If you don’t have Java icon, this means that you don’t have it so go to http://www.oracle.com/technetwork/java/javase/downloads/index.html and download 32 bit Java Platform (JDK).
![java check](https://raw.github.com/erdemire/Figures/master/javacheck.jpg)

2. Go to Cygwin’s website(  http://www.cygwin.com/ ), download and run setup.exe Select Install from Internet, use C:\cygwin for root directory, direct connection options. 
![cygwin setup](https://raw.github.com/erdemire/Figures/master/cygwinsetup2.jpg)
3. Choose the closest server to download the packages. For our case, it is ftp.gtlib.gatech.edu. It will ask you the packages you want to download and you will see that some packages have already been downloaded. Select and install these additional packages to cygwin.
![packages cygwin](https://raw.github.com/erdemire/Figures/master/packagestoinstall.jpg)
4. Go eclipse website (http://eclipse.org/downloads/ ) and download 32 bit eclipse. After you download eclipse, you do not need to run a setup file to install it. Only open the zip file and extract the eclipse file to you C: drive. This means that your eclipse will be at C:\eclipse location.  
![eclipse setup](https://raw.github.com/erdemire/Figures/master/eclipsesetup.jpg)
5. You need to install some packages to compile gygwin, mingw and visual c++ files usign this ide. So open eclipse, go to help and press Install new software…. 
![eclipse1](https://raw.github.com/erdemire/Figures/master/eclipsepack1.jpg)
6. Choose All Available Sites by pressing the arrow next to “work with” edit box. Select the packages shown below and install them by pressing next and finish.
![eclipse2](https://raw.github.com/erdemire/Figures/master/eclipsepack0.jpg)
7. You need to install some packages to compile TinyOS programs from Eclipse. The website http://tos-ide.ethz.ch/wiki/ shows the installation in detail, but this website hasn’t been updated for a while so I will show you the same steps with an updated version below.
8. Open your eclipse program and go to help and press install new software…
![eclipse1](https://raw.github.com/erdemire/Figures/master/eclipsepack1.jpg)
9. A window will pop up, showing you the available software. In order to download yeti software, first we need to enter the server address by pressing add… button and entering http://tos-ide.ethz.ch/update/site.xml to the location field. Press OK.
![eclipse 3](https://raw.github.com/erdemire/Figures/master/eclipsepack2.jpg)
10. In this window, you will select the packages to install. Select all the yeti packages, except than the Yeti 2- Tiny OS 2.x on Unix. Be careful, If you install this package, you won’t be able to test you TinyOS installation and while compiling it will give some weird errors. Press nest and finish later to install all the packages for yeti.
![eclipse 4](https://raw.github.com/erdemire/Figures/master/eclipsepack3.jpg)
11. We need to install Graphical Editing Framework, so do the same steps a and b again but this time enter http://download.eclipse.org/releases/europa/, to the location and press OK. You will see the list of the packages to download. GO to category Graphical Editing and Frameworks and choose only Graphical Editing Framework and install this.
![eclipse 5](https://raw.github.com/erdemire/Figures/master/eclipsepack4.jpg)
12. It is time to test and compile TinyOS program. First of all by pressing the button and selecting the TinyOS, we can switch the perspective to TinyOS perspective  
![tinyos0](https://raw.github.com/erdemire/Figures/master/tinyos1jpg.JPG)
13. Go to Window and select preferences. 
![tinyos1](https://raw.github.com/erdemire/Figures/master/tinyos0.JPG)
14. Enter these  environment variables like that:
![tinyos4](https://raw.github.com/erdemire/Figures/master/tinyos4.JPG)
15. You will also notice that TinyOS button has added to the menubar of the eclipse. Press this and select Check Installation to be sure that everything has installed correctly.
![tinyos2](https://raw.github.com/erdemire/Figures/master/tinyos2jpg.JPG)
16. When you press you notice that eclipse will start to check some variables below, be sure that there is no error there. If you see some errors, recheck the previous steps.
![tinyos3](https://raw.github.com/erdemire/Figures/master/tinyos3.JPG)
17. Time to build the first program. Go to new, then press example 
![tinyos5](https://raw.github.com/erdemire/Figures/master/tinyos5.JPG)
18. Select TinyOS Example.
![tinyos6](https://raw.github.com/erdemire/Figures/master/tinyos6.JPG)
19. Enter a name for your project and choose these options to build the Blink example. When you press finish,  wait for a while for eclipse parse and put all the files in order.
![tiny0s7](https://raw.github.com/erdemire/Figures/master/tinyos7.JPG)
20. When it is done you will see this project and the exe file like that:
![tinyos8](https://raw.github.com/erdemire/Figures/master/tinyos8.JPG)
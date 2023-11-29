**For MacOS**
1) Install Xcode from App Store;
2) Download gfortran package from http://hpc.sourceforge.net/ , go to **Binaries** and chose the package (gfortran only) that is suitable for your OS;
3) Locate Terminal to the folder where gfortran was downloaded by dragging and dropping the folder icon on the terminal icon;
4) Install gfortran by typing and entering the command   `sudo tar -xvf gfortran-4.9-bin.tar -C /`. Note that you need to replace 4.9 in the command with the version number that you downloaded.
5) Download and install Aquamacs from http://aquamacs.org/. You can skip this step if you have other code readers, XCode, or Python readers (Spyder) for example.
6) Download and install Paraview from http://www.paraview.org/download/.

**Using Linux subsystem with Windows**
1) Install a code reader. Programmer's Notepad is an option. You can skip this step if you have other code readers, Spyder for example.
2) Download and install Paraview from http://www.paraview.org/download/.
3) Install Windows terminal. See the documentation [here](https://docs.microsoft.com/en-us/windows/terminal/install/ ).
4) Use the Windows Terminal to install Windows Subsystem for Linus (**wsl**). You can intall it by run this command in the Windows Terminal `wsl -install`. See the documentation [here](https://docs.microsoft.com/en-us/windows/wsl/install). But before you install wsl, you need to check if the **wsl** is an available feature for Windows. In Windows Search Bar, look for "Turn Windows features on or off". Launch it and scroll down until you find "Windows Subsystem for Linux". You will find it not checked. So you neeed check it and then you PC will ask for a reboot. 
5) Set up your Linus user info. See the documentation [here](https://docs.microsoft.com/en-us/windows/wsl/setup/environment#set-up-your-linux-user-info). 
6) Once the **wsl** is installed, use command wsl.exe to open it in the Windows Terminal. If all is successful, you will be able to use the command `make` in wsl. 
7) You may need to install gfortran in the wsl as well. The command `sudo apt-get install gfortran` should do the fortran installation. 
8) Now you can run DAC in wsl. 

 
**For Linux system directly**
1) make sure you have gfortran, gcc installed.  


 
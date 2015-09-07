### Ubuntu installation notes for clamtk-gnome add-on  
  
Typically you can just doubleclick the .deb to install it.  Just in case you want or need to do it by commandline, here are some quick instructions:  
  
  
1. First, install the .deb:  
  
    ```bash 
    sudo dpkg -i clamtk-gnome_0.01-1_all.deb  
    ```  
  
2. If you see installation errors (e.g., missing dependencies such as python-nautilus), do this:  
  
    ```bash
    sudo apt-get install -f  
    ```  
  
Note that you may have to log out and log back in for the context menu goodness.  
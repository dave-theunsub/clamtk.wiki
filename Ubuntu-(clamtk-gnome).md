### Ubuntu installation notes for clamtk-gnome add-on  
  
Typically you can just doubleclick the .deb to install it.  
  
Here's how to install it by commandline:  
  
1. First, install the .deb:  
  
    ```  
    sudo dpkg -i clamtk-gnome_0.01-1_all.deb  
    ```  
  
2. If you see installation errors (e.g., missing dependencies such as python-nautilus), do this:  
  
    ```  
    sudo apt-get install -f  
    ```  
  
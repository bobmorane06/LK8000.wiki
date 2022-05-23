## Windows Subsystem for Linux / WSL2
A convenient option to build LK8000 on Windows PCs without running a Virtual Machine is to use a command-line Ubuntu via Windows Subsystem for Linux (WSL2) that boots in seconds vs. a traditional VM. 

If WSL2 isn't installed on your machine there are many tutorials online, basically it entails adding the feature to Windows (Control Panel / Programs / Programs and Features / Turn Windows features on or off / Enable Windows subsystem for Linux), and next installing Ubuntu from the Windows Store. Ensure you have the proper Windows version: Windows 10 version 2004 and higher (Build 19041 and higher) or Windows 11 (prerequisites as of May 2022). Microsoft's instructions to setup WSL2 can be found [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10). Interesting tips to setup a development environment [here](https://docs.microsoft.com/en-us/windows/wsl/setup/environment).

Additionally you may want to install the enhanced Windows Terminal from the Windows Store that offers a few bells & wistles such as tabs support.  

### Setup your environment
Now that WSL2 is setup, open your new Ubuntu terminal and follow the [[Linux]] steps. 

#### Symlinks for android build
If you intend to build for android, don't forget about symlinks: when cloning your LK8000 fork, run WSL **as admin** and clone your repo with symlinks. If you forget this step some symbolic links will be wrong and the android build will fail.
```
git clone -c core.symlinks=true https://github.com/your_git_user/LK8000.git
```

If you haven't done so, [[Install-GeographicLib--(v6.1-and-later)]]

Also install MinGW: 
```
sudo apt install mingw-w64
```

Build for PC, from the root of the LK8000 project with:
```
make TARGET=PC
```
Note: if you want a shorter build time, add a -j16 (or whatever number of threads you want to assign to it) to the make command. 

Build for Linux should work, you can even run the GUI app from WSL, see **Testing LK8000 on WSL** at the end of this page. 
```
make TARGET=LINUX
```


[[Android]] requires further steps. 

### Visual Studio Code and WSL
If you install the [Remote WSL extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl) in vscode Windows, you can then launch it in bash/zsh from the root of the LK8000 project with:
```
code .
```
This will open Visual Studio Code from Windows but access your repo in WSL Linux and deal with the Windows/Linux file systems without messing up files. 
 
Popular and useful extensions in vscode are:
* C/C++
* Git Lens
* Git Graph
* GitHub Pull Requests and Issues

Note: If WSL2 is installed, virtualbox won't work, unless you disable Nested VT-x/AMD-V for the VM (which unfortunately will make your VM very slooow)

### Testing LK8000 on WSL
WSL2 allows to run graphical apps on Windows, either by redirecting the DISPLAY to Windows, or natively depending on the version of Windows you run.
#### On Windows 11
Provided you run Windows 11 Build 22000 or later, you will be able to execute a GUI app (hence LK8000) from WSL2 without any additional configuration. 

#### If you're on Windows 10
If you're on Windows 10, you need to redirect the DISPLAY to the Windows environment and setup an X server running on Windows. 

Examples of X servers are [VcXsrv Windows X Server](https://sourceforge.net/projects/vcxsrv/) (free), [Cygwin/X](http://x.cygwin.com/) (free), [XWming](http://www.straightrunning.com/XmingNotes/) (free or donation-ware) or [X410](https://x410.dev/) (paid).

A simple way to redirect the DISPLAY variable is to add the following line to your `~/.bashrc` file or in `~/.zshrc` (if using zsh instead of bash).
```
export DISPLAY="`grep nameserver /etc/resolv.conf | sed 's/nameserver //'`:0"
```
Don't forget to run `source ~/.bashrc` or `source ~/.zshrc` to reload the new environment variables values. 

Once you've built the Linux version of LK8000, `cd` to the folder where you copied the Linux binaries and LK8000 distribution folders and simply run it with `./LK8000-LINUX`. It's a bit slower to launch than running `LK8000-PC.exe` from Windows, but it works as well and is great for debugging from WSL2.
## Windows Subsystem for Linux / WSL2
A convenient option to build LK8000 on Windows PCs without running a Virtual Machine is to use a command-line Ubuntu via Windows Subsystem for Linux (WSL2) that boots in seconds vs. a traditional VM. 

If WSL2 isn't installed on your machine there are many tutorials online, starting with [Micosoft's instructions](https://docs.microsoft.com/en-us/windows/wsl/install-win10). Ensure you have the proper Windows version: Windows 10 version 2004 and higher (Build 19041 and higher) or Windows 11 (prerequisites as of May 2022).  

Interesting tips to setup a development environment [here](https://docs.microsoft.com/en-us/windows/wsl/setup/environment).

Additionally you may want to install the enhanced Windows Terminal from the Windows Store that offers a few bells & wistles such as tabs support.  

_Known limitation_: If WSL2 is installed, virtualbox won't work, unless you disable Nested VT-x/AMD-V for the VM, which unfortunately will make your VM very slooow.

### Build for Linux
Nothing different from native linux machines or VMs, just follow the [[Linux]] steps. 

With WSL2 (not with WSL) you can even run the linux GUI app from the WSL terminal, see at the end of this page [Testing LK8000 on WSL](#Testing-LK8000-on-WSL).

### Build for Android (symlinks constraint)
If you intend to build for android, as WSL can't create symlinks on an NTFS drive, you must add a symlinks option when cloning your LK8000 fork. Open WSL **as admin** and run the following commands: 

```
git clone -c core.symlinks=true https://github.com/your_git_user/LK8000.git
git submodule update --init --recursive
```
If you missed this step, some symbolic links will be wrong and the android build will fail. You can add  symlinks support after your intial clone by using:
```
git config --global --add core.symlinks true
```

Then follow the [[Android]] build directions. 

### Build for PC

If you haven't done so, [[Install-GeographicLib--(v6.1-and-later)]]

Also install MinGW: 
```
sudo apt install mingw-w64
```

Build for PC, from the root of the LK8000 project with:
```
make TARGET=PC
```
To move files to Windows (outside of WSL2), simply copy to /mnt/c/_your_path_to_LK8000, e.g.:
```
make TARGET=PC distrib
cp -R ./Distrib/PC/LK8000 /mnt/c/_your_path_to_LK8000
``` 

### Visual Studio Code and WSL
If you install the [Remote WSL extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl) in vscode Windows, you can then launch it in bash/zsh from the root of the LK8000 project with:
```
code .
```
This will open Visual Studio Code from Windows but access your repo in WSL Linux and deal with the Windows/Linux file systems without messing up files. 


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

Deploy the distribution folder contents to your home folder with the `install` option, `cd` to the folder and simply run it:
```
make TARGET=LINUX install
cd ~/LK8000
./LK8000-LINUX
```
It may be a bit slower to launch than running `LK8000-PC.exe` from Windows, but it works as well and is great for debugging from WSL2.
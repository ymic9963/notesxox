- This is a short guide for how to install and use [KiRI](https://github.com/leoheck/kiri)) which is a tool that helps visualise the changes between different commits in a KiCAD project.
- ## WSL Setup
	- KiRI currently needs to work from the Windows Subsystem for Linux (WSL). Follow the instructions below to setup that environment.
	- Do `wsl --install` in your PowerShell to install WSL Ubuntu 24.04.
	- To enter WSL it is recommended to start a new Ubuntu terminal.
	- Enter WSL and run `sudo apt update` and `sudo apt upgrade` to update package lists and install new versions of installed packages.
	- Run these commands below which are from the [KiCAD Linux installation instructions](https://www.kicad.org/download/linux/),
		- ```
		  sudo add-apt-repository ppa:kicad/kicad-9.0-releases
		  sudo apt update
		  sudo apt install kicad
		  ```
	- The project repos need to be accessed from WSL, but due to some differences between Linux and Windows, the repos need to be cloned inside WSL. That can be accomplished without any ssh key generation by cloning the repos using HTTPS.
- ## KiRI Installation
	- Install kiri using this command from [the KiRI repository](https://github.com/leoheck/kiri/blob/main/INSTALL.md#installing-kiri),
		- ```
		  bash -c "INSTALL_KIRI_REMOTELLY=1; \
		      $(curl -fsSL https://raw.githubusercontent.com/leoheck/kiri/main/install_kiri.sh)"
		  ```
	- Open your `.bashrc` by executing `cd ~` to go to your home directory. You can then view all of the files there including hidden ones by doing `ls -a`, which would also list your `.bashrc` file. Then type `nano .bashrc` to start editing the file.
	- Append this in your `~/.bashrc` by copying it, navigating to the end of the file with the arrow keys, and pressing Ctrl+V. Once done, press Ctrl+X to exit and make sure to press the Y key to save when prompted.
		- ```
		  # WINDOWS USERS
		  # KiRI Environment
		  eval $(opam env)
		  export KIRI_HOME=${HOME}/.local/share/kiri
		  export PATH=${KIRI_HOME}/submodules/KiCad-Diff/bin:${PATH}
		  export PATH=${KIRI_HOME}/bin:${PATH}
		  
		  # Set DISPLAY to use X terminal in WSL
		  # In WSL2 the localhost and network interfaces are not the same than windows
		  if grep -q "WSL2" /proc/version &> /dev/null; then
		      # execute route.exe in the windows to determine its IP address
		      export DISPLAY=$(route.exe print | grep 0.0.0.0 | head -1 | awk '{print $4}'):0.0
		  
		  else
		      # In WSL1 the DISPLAY can be the localhost address
		      if grep -qi "Microsoft" /proc/version &> /dev/null; then
		          export DISPLAY=127.0.0.1:0.0
		      fi
		  fi
		  ```
	- Make sure `dos2unix` is installed with `sudo apt install dos2unix`, and that `opam` is installed with `sudo apt install opam`. Optionally run `opam init` to initialise it.
- ## Usage
	- Run kiri by navigating to your KiCAD project root directory and run the following command,
		- ```
		  kiri <KiCAD project file>
		  ```
	- If it hangs or doesn't work, terminate the process by pressing Ctrl+C and use the `-k` option like so,
		- ```
		  kiri <KiCAD project file> -k
		  ```
	- The `-k` option is to force kiri to use `kicad-cli` which was proven to be more reliable.
	- For more options, including limiting the number of commits loaded, use the `--help` option,
		- ```
		  kiri --help
		  ```
	- Make sure to exit that page by pressing the key `q` when done.
	- Once the kiri command finishes, it should create a local webserver that you can enter by simply pressing Ctrl and clicking on the link in the terminal window. Once opened, pressing the `i` key will list the different ways of navigating the KiRI page.
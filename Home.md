Welcome to the POTA-Logger wiki!

[install.sh](vscode-webview://0smhj95nd6aki12h4fjaptp2im3uo4b3604uk3nc6st48ft4ctpu/install.sh) is created in the project root. Here's what it does:

Checks Python 3.6+ is installed, exits with a clear error if not
Detects the distro (apt, dnf, pacman, zypper) and installs python3-tk automatically if Tkinter is missing
Copies potahunter.pyw to ~/.local/share/potahunter/ (no root needed)
Creates a potahunter launcher at ~/.local/bin/potahunter so the user can just type potahunter in any terminal
Creates a .desktop entry so it appears in GNOME/KDE/XFCE app menus
Pre-creates ~/HamLog/ for config and log files
Warns the user if ~/.local/bin isn't on their PATH yet
Users just run bash install.sh from the project directory. potahunter.pyw is untouched and continues to work on Windows as-is.

## General

<details>
<summary><b>Not sure if virtualization is enabled on my machine</b></summary>

- From BIOS, verify that Intel Virtualization Technology or VT-x is enabled.
</details>

<details>
<summary><b>Cannot install a prerequisite tool</b></summary>

- Check specific instructions for your OS below.
</details>

<details>
<summary><b>Downloading the VM image is slow (it's not my internet)</b></summary>

- Downloading from GitHub releases in the terminal can be a bit slower than using a download manager, you may download the VM image directly from the same link in `labenv.yaml` and place it in Lima cache under `~/.cache/lima` (Linux/macOS) or `AppData/local/lima` (Windows) under `download/by-url-sha256/<hash>/data` 
</details>

<details>
<summary><b>Cannot access server/IDE/studio over port 3000/9000/8080</b></summary>

- Port conflicts? Maybe the VM starting logs mention `not forwarding 0.0.0.0:3000`. Check if the port is being used by another program on your machine and close that program.
  
  - Check `netstat -aon | findstr :3000` for Windows and `sudo lsof -i:3000` on Linux/macOS.

- Try closing/disabling VPN if you have one enabled.
</details>

<details>
<summary><b>VM started successfully, but server is not accessible at port 3000</b></summary>

- Run in your OS terminal (prefer Git Bash on Windows)
  
  ```bash
  # Connect to the vm
  limactl shell labenv
  
  # Check server status
  sudo systemctl status labenv
  
  # Start the app manually and check logs
  cd /app
  npm run start 
  ```
</details>

<details>
<summary><b>Studio tab is not working (studio server not accessible on port 9000)</b></summary>

- Studio is a container running inside the VM. Run inside labenv terminal then refresh page or tab.
  
  ```bash
  # Make sure you have the latest stable image
  docker pull sh3b0/studio:stable
  
  # Check if already running, check logs
  docker ps
  docker logs -f studio
  
  # Check if exited, remove stopped containers
  docker ps -a
  docker container prune -f
  
  # Start again if not running
  docker run -p9000:9000 -d --name studio --network lab_net -v /home/ubuntu/recordings:/recordings sh3b0/studio:stable
  ```
</details>

<details>
<summary><b>I cannot copy-pasta from slide viewer, terminal, or IDE</b></summary>

- Highlight the text to be copied, check if the option to copy is available. Try again while holding Shift key. Report browser version if you still encounter issues.

- Copy from terminal should automatically work when you select text (check `~/.config/zellij/config.kdl` if you want to change this behavior by setting `copy-on-select false` and setting another shortcut: `Alt+c` is set by default)

- Access IDE on port 8080, it should prompt for clipboard access.
</details>

<details>
<summary><b>VM is not internet-connected</b></summary>

- VPN networking may interfere with labenv networking, try disabling VPN.
</details>

<details>
<summary><b>VM is generally slow on my machine</b></summary>

- Try reducing the `cpus` and `memory` requirements from `labenv.yaml` for a low-end PC. If still slow, maybe the container mode is more suitable for your usecase. 
</details>

<details>
<summary><b>Refreshed the page, my report was not fully restored</b></summary>

- Before refreshing, make sure the report content is saved to `README.md` (check `workshop` directory in IDE). It may take a second or so from the moment you make updates, and you may need to refresh file system contents from the left panel in IDE.

- The content is later loaded from the same README file on page load.

- Make sure that you're using labenv from only one tab. Using more will create conflicts.
</details>

<details>
<summary><b>Pressing Ctrl+W closed browser tab! I wanted to do something else in terminal</b></summary>

- You're using a terminal embedded in a browser webpage, browser shortcuts must have precedence. Remap the problematic shortcut from the tool settings or `~/.config/zellij/config.kdl`
</details>

<details>
<summary><b>My terminal is showing strange-looking characters</b></summary>

- Trying to `cat` a binary file or non-printable ascii characters can confuse your terminal like that.

- Refresh the page -> login under a different username -> open session manager (`ctrl+o` followed by `w`) -> delete the problematic session -> start over.
</details>

## Windows

<details>
<summary><b>Cannot find `Windows Hypervisor Platform` or `Hyper-V` in `Turn windows features on or off`.</b></summary>

- Maybe your Windows edition is "Home", try changing to Pro.
</details>

<details>
<summary><b>Cannot install a prerequisite tool (qemu/lima) via winget</b></summary>

- Try downloading and installing manually ([qemu for windows](https://weilnetz.de), [lima](https://github.com)) 
</details>

<details>
<summary><b>QEMU/Lima is not accessible from Git Bash</b></summary>

- Run (Win + R) -> `sysdm.cpl` -> Advanced -> Environment Variables -> Ensure the `Path` variable is updated (for both user and system) 

- Add paths for QEMU `C:\Program Files\qemu` and Lima `C:\Program Files\lima\bin` (verify actual paths on your system).

- Restart terminal or vscode.
</details>

<details>
<summary><b>Cannot fully delete the VM to create it again</b></summary>

- Hmm...
  
  ```bash
  limactl delete labenv -f
  limactl list # VM still listed?
  
  # Close qemu tasks from task manager
  #  then try removing directory manually
  rm -rf ~/.lima/labenv
  ```
</details>

## macOS

<details>
<summary><b>Cannot install a prerequisite tool (qemu or lima) with `brew`</b></summary>

- Pre-compiled binaries may not be available for an old macOS version, try with MacPorts as well (`sudo port install qemu`).

- Compiling from source would require `gcc` and `make` so make sure you have them installed as well.
</details>

<details>
<summary><b>Cannot split terminal with `Alt+n` on macOS</b></summary>

- The `option` key should be the equivalent for `Alt` on macOS. If not working, you can change the key-binding from `~/.config/zellij/config.kdl`

- You can also split terminal with `Ctrl + p` (pane mode), followed by `r`, `d`, or  `n` to open a new terminal.
</details>

<details>
<summary><b>VM is generally slow</b></summary>

- If you're on macOS 13+ on Apple Silicon, using `vz` with the `aarch64` labenv image should be faster for your usecase, follow the instructions in `labenv.yaml` comments.
</details>

## Linux

<details>
<summary><b>Lima installation commands on Linux are showing permission errors</b></summary>

- Run the commands from `bash` as a superuser (the command needs to write files under `/usr/local`)
</details>

<details>
<summary><b>Warning on Linux about KVM not accessible and potential poor VM performance</b></summary>

- Ensure you have KVM enabled (needs `cpu-checker` package on debian-based distros)
  
  ```bash
  kvm-ok
  ```

- Enable kvm kernel module, also make sure `libvirtd` is running. Conflicts may happen if VirtualBox is being used on the same machine, so make sure to close it first.
  
  ```bash
  sudo modprobe kvm-intel # or kvm-amd
  sudo systemctl start libvirtd
  ```
</details>

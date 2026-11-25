# 🧰 Post-Format Console Configuration Manual

:leftwards_arrow_with_hook: [python-cybersecurity-tools](../README.md)


Guide to restoring and customizing your work environment on Windows with support for WSL, PowerShell, CMD, and Oh-My-Posh. Ideal for developers and enthusiasts who want an efficient and visually appealing setup.


---

## 📦 Installation Order

### 1. Install PowerShell 7
- Download from [GitHub Releases](https://github.com/PowerShell/PowerShell/releases) or Use winget
  Search Version
  ```bash
  winget search Microsoft.PowerShell
  ```
  Select version with ID and install
  ```bash
  winget install --id Microsoft.PowerShell --source winget
  ```
- Verify with:
  ```bash
  pwsh
  ```

  🚫 Hide Windows PowerShell (v5) from Windows Terminal
  1. Open Windows Terminal.
  2. Click the dropdown arrow (˅) next to the tab bar and select Settings.
  3. In Startup > Default Profile, set it to PowerShell 7 (or your preferred shell).
  4. Go to Profiles > Windows PowerShell (this is version 5).
  5. Scroll down and enable Hide profile from dropdown.
  6. Save the changes and close the settings.

### 2. Install Python
- Download from [python.org](https://www.python.org/downloads/)
- Check the "Add Python to PATH" option during installation
- Verify the installation:
  ```bash
  python --version
  ```
  
### 3. Install Git
- Download from [git-scm.com](https://git-scm.com/) or Winget
  ```powershell
  winget install --id Git.Git -e --source winget
  ```
- During setup:
  - "Use Git from the command line and also from 3rd-party software"
  - "Checkout as-is, commit Unix-style line endings"

- Configure Git:
  1. Open Windows Terminal.
  2. Click the dropdown arrow (˅) next to the tab bar and select GitBash.
     
  ```bash
  git config --global user.name "YourName"
  git config --global user.email "youremail@example.com"
  ```
- Verify config:
  ```bash
  git config list
  ``` 

### 4. Install Miniconda (optional)
- Download from [anaconda.com](https://www.anaconda.com/)
- Create virtual environments using `conda` or use `venv` for a lighter setup

> install Conda:
> ```cmd
> curl https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe --output .\Miniconda3-latest-Windows-x86_64.exe
> ```

  ➕ Add Anaconda PowerShell Prompt to Windows Terminal (Manual Method)
  1. Search for Anaconda PowerShell Prompt in the Windows Start Menu.
  2. Right-click > Open file location.
  3. In the File Explorer window, right-click on the shortcut > Properties.
  4. Go to he Shortcut tab:
    - Copy the content from Target (this is your launch command).
    - Click Change Icon and copy the path of the icon shown there.
  5. Now open Windows Terminal > Settings.
  6. Add a New Profile:
    - Name: Anaconda PowerShell
    - Command line: Paste the value copied from the Target field.
    - Icon: Paste the path from the Change Icon window.
  7. Save the changes and you're done!
  
  > Repeat the same steps for the Anaconda Prompt (CMD version) if desired.

#### ➕ Initialize Conda for ZSH
  1. Download Miniconda in your home directory (`~/Download/`).
     ```bash
     wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
     ```
  2. Install Miniconda
      ```bash
      bash Miniconda3-latest-Linux-x86_64.sh
      ```

      During installation:
      - Accept the license
      - Install path: ~/miniconda3
      - Initialize Conda → YES
  2. Initialize Conda for ZSH:
     ```bash
     conda init zsh
     ```
  3. Reload the shell:
     ```bash
     source ~/.zshrc
     ```
  4. Verify installation:
     ```bash
     conda --version
     ```

  ➕ Create and use a Conda environment
  ```bash
  conda create -n lab python=3.12
  conda activate lab
  ```

### 5. WSL and Linux Distribution Setup

**Prerequisites**

  1. Enable WSL from "Turn Windows features on or off":
    - Check the box: Windows Subsystem for Linux
    - Check the box: Virtual Machine Platform
  2. Restart your PC.
  3. Open Task Manager > Performance and check that Virtualization is enabled in your system.

  Install WSL with Your prefer distribution

  ```powershell
  wsl --list --online
  wsl --install -d kali-linux
  ```
  > Make sure to restart and open Linux Distribution at least once to complete the installation.
  
  ### _Troubleshooting:_
  If you get the error `Wsl/CallMsi/Install/REGDB_E_CLASSNOTREG`:
  1. Visit the [WSL releases page](https://github.com/microsoft/WSL/releases/)
  2. Download and install the **latest version** for your system
  3. Verify installation with:
  ```powershell
  wsl --list --online
  ```

  ### _Win-Kex On Kali-Linux:_
  Win-KeX provides a GUI desktop experience for Kali Linux in Windows Subsystem for Linux (WSL 2)
  1. Visit the [Win-Kex](https://www.kali.org/docs/wsl/win-kex/#install-win-kex).
  2. Install Win-Kex and include large Kali-linux and shortcut on Terminal. 
  ```powershell
 kali@kali:~$ sudo apt update
 kali@kali:~$
 kali@kali:~$ sudo apt install -y kali-win-kex
  ```

---

## 💻 Consoles and Customization

### 6. Verify if Windows Terminal was installed (recommended)
- From Microsoft Store or [GitHub](https://github.com/microsoft/terminal)

### 7. Install Clink (for CMD)
- Download from [chrisant996/clink](https://github.com/chrisant996/clink/releases)
> Enhances CMD experience and allows the use of Oh-My-Posh

### 8. Install Oh-My-Posh PowerShell
- [Oh-My-Posh Page](https://ohmyposh.dev/docs/installation/windows)
  
```powershell
winget install JanDeDobbeleer.OhMyPosh -s winget
```
- After installation, **close** the console
- **Run as Administrator**, then execute:
```powershell
oh-my-posh font install
```
- Select your preferred font (e.g., FiraCode)
- Open Windows Terminal > Settings > Defaults > Appearance:
  - **Font face**: select preferred font (e.g., `FiraCode Nerd Font Mono`)
  > Mono fonts are recommended to maintain correct spacing
- Try open
   ```powershell
  notepad $PROFILE
  ```
  When the above command gives an error, make sure to create the profile first and add the oh-my-posh init above.
  
  ```powershell
  New-Item -Path $PROFILE -Type File -Force
  ```
  add next line, save and rebbot terminal
  ```text
  oh-my-posh init pwsh --config "$env:POSH_THEMES_PATH/craver.omp.json" | Invoke-Expression
  ```
  > use comand `set` on CMD for search environment variables
  Now install Terminals-Icons 
  ```powershell
  Install-Module -Name Terminal-Icons -Repository PSGallery
  ```
  Now add this line to `$PROFILE` this use icons and can use ListView
  
  ```powershell
  Import-Module Terminal-Icons
  Set-PSReadLineOption -PredictionViewStyle ListView
  ```
#### CMD + Clink:
  1. In CMD, check if `oh-my-posh` works.
  2. Run `clink info` and locate the scripts folder.
  3. Copy the path to your `%LocalAppData%\clink\scripts` folder.
  4. Create a file named `oh-my-posh.lua` in that folder.
  5. Add this line (update `<YourUser>` accordingly):
  ```lua
  load(io.popen('oh-my-posh init cmd --config "C:/Users/<YourUser>/AppData/Local/Programs/oh-my-   posh/themes/craver_edit.omp.json"'):read("*a"))()
  ```
  6. To find the correct path, use `set` in CMD and search for `oh-my-posh` theme paths.
  7. Restart CMD and execute:
  ```bash
  clink set prompt.transient always
  ```
  > This ensures a clean one-line prompt each time.

---

#### WSL (bash):
```bash
eval "$(oh-my-posh init bash --config ~/.poshthemes/craver-style.omp.json)"
```
---


## 🐧 Ubuntu (native Bash): Oh My Posh + Atomic + Nerd Fonts + ble.sh

> **Lab log — 2026-11-24.** This section documents a real Ubuntu Bash troubleshooting session. Unlike the WSL and Windows instructions above, these steps apply to **native Ubuntu Linux**. Tested environment: Bash (\`/bin/bash\`), Oh My Posh \`33.4.0\`, and ble.sh \`0.4.0-devel4+1529427\`.

### Goal and symptoms

Configure the **Atomic** theme in Bash, restore missing glyphs/icons using a Nerd Font, and enable a **transient prompt** so previous commands have a short prompt (for example, \`❯\`) while the active line keeps the full Atomic appearance.

During troubleshooting we observed:

| Symptom / test | Observation | Action / interpretation |
| --- | --- | --- |
| Orange/blue boxes and broken icon glyphs in Oh My Posh | Initial terminal screenshot showed missing symbols | Install a Nerd Font **and select it in the terminal profile** |
| Atomic renders but previous prompts stay expanded | Theme displayed correctly, transient behavior absent | Installing Oh My Posh alone is not enough for this Bash setup |
| \`echo "$SHELL"\` | \`/bin/bash\` | Use \`oh-my-posh init bash\`, not the Zsh/PowerShell instructions |
| \`oh-my-posh version\` | \`33.4.0\` | Recorded version for reproducibility |
| \`echo "$POSH_THEME"\` | Empty | Not a reliable test of which configuration is currently loaded |
| \`head -n 25 ~/.config/oh-my-posh/atomic.omp.json\` | \`transient_prompt\` was present | JSON property was in place; behavior still missing |
| \`echo "$BLE_VERSION"\` | \`0.4.0-devel4+1529427\` | ble.sh installation and initialization succeeded |
| \`oh-my-posh print transient --config ~/.config/oh-my-posh/atomic.omp.json\` | Rendered \`❯\` | The theme could render the transient template; the history behavior required Bash integration |
| Manual ble.sh transient options | User confirmed: **“perfecto”** | Resolution for this session |

### 1. Install and select a Nerd Font

Install Meslo Nerd Font (if not installed):

\`\`\`bash
oh-my-posh font install meslo
fc-cache -fv
fc-list | grep -i meslo
\`\`\`

In the terminal's **Preferences → Profile → Custom font**, select **MesloLGM Nerd Font Mono** (or the installed Meslo Nerd Font Mono variant). Merely installing the font does not change the font used by the terminal. Reopen the terminal and verify glyphs:

\`\`\`bash
printf '\ue0b0 \ue0b2 \uf09b \uf17c \uf120 \uf023\n'
\`\`\`

### 2. Download and configure Atomic

\`\`\`bash
mkdir -p "$HOME/.config/oh-my-posh"

curl -fsSL \
  https://raw.githubusercontent.com/JanDeDobbeleer/oh-my-posh/main/themes/atomic.omp.json \
  -o "$HOME/.config/oh-my-posh/atomic.omp.json"
\`\`\`

Edit the downloaded file:

\`\`\`bash
nano "$HOME/.config/oh-my-posh/atomic.omp.json"
\`\`\`

Add the following **top-level property** to the existing JSON object, separated by a comma from the next property. **Do not replace the complete Atomic JSON file with this fragment**:

\`\`\`json
"transient_prompt": {
  "background": "transparent",
  "foreground": "#7aa2f7",
  "template": "❯ "
},
\`\`\`

Validate and test:

\`\`\`bash
python3 -m json.tool "$HOME/.config/oh-my-posh/atomic.omp.json" > /dev/null && echo "JSON OK"
oh-my-posh print transient --config "$HOME/.config/oh-my-posh/atomic.omp.json"
\`\`\`

If the second command renders \`❯\` but earlier terminal prompts still display Atomic in full, continue with ble.sh. **The print command only renders the configured transient template; it does not activate the interactive feature by itself.**

### 3. Install ble.sh (Bash Line Editor)

For this environment, ble.sh enabled the Bash line-editing integration needed to control previous prompts.

\`\`\`bash
sudo apt update
sudo apt install -y git make gawk

git clone --recursive --depth 1 \
  https://github.com/akinomyoga/ble.sh.git "$HOME/ble.sh"

make -C "$HOME/ble.sh" install PREFIX="$HOME/.local"
\`\`\`

> If the source directory already exists, do not blindly clone over it. Check \`~/ble.sh\` and reuse the existing installation or consult the upstream installation instructions.

Back up Bash configuration:

\`\`\`bash
cp "$HOME/.bashrc" "$HOME/.bashrc.bak"
nano "$HOME/.bashrc"
\`\`\`

Use the following **single initialization sequence** in \`~/.bashrc\`. Remove/comment older, duplicate \`oh-my-posh init\` lines before adding it:

\`\`\`bash
# Bash Line Editor: load but attach after the prompt is initialized
source "$HOME/.local/share/blesh/ble.sh" --noattach

# Oh My Posh — Atomic
eval "$(oh-my-posh init bash --config "$HOME/.config/oh-my-posh/atomic.omp.json")"

# Explicit transient prompt behavior (working workaround in this session)
bleopt prompt_ps1_transient=always
bleopt prompt_ps1_final='$(oh-my-posh print transient --config "$HOME/.config/oh-my-posh/atomic.omp.json")'

# Attach ble.sh once the prompt is ready
ble-attach
\`\`\`

Apply changes and verify:

\`\`\`bash
exec bash
echo "$BLE_VERSION"
whoami
pwd
ls
\`\`\`

**Expected behavior:** only the **current** prompt displays the full Atomic segments; previous prompt lines collapse to the blue \`❯\` when commands are executed. This was the desired result reported at the end of the session.

### 4. Troubleshooting checklist

Check the shell, version, and initialization entries:

\`\`\`bash
echo "$SHELL"
oh-my-posh version
grep -nE 'ble.sh|ble-attach|oh-my-posh|prompt_ps1_' "$HOME/.bashrc"
\`\`\`

Check the theme syntax and transient template:

\`\`\`bash
python3 -m json.tool "$HOME/.config/oh-my-posh/atomic.omp.json" > /dev/null
grep -n 'transient_prompt' "$HOME/.config/oh-my-posh/atomic.omp.json"
oh-my-posh print transient --config "$HOME/.config/oh-my-posh/atomic.omp.json"
\`\`\`

Check ble.sh in the active interactive session:

\`\`\`bash
echo "$BLE_VERSION"
bleopt | grep -E 'prompt_ps1_(transient|final)'
\`\`\`

Common causes: the terminal profile is not using the Nerd Font; the theme path is wrong; duplicate shell initializers override one another; ble.sh was not loaded or attached; the \`transient_prompt\` block exists but transient handling was not enabled in the interactive Bash session.

**Rollback** (restores the prior Bash configuration only, without uninstalling the font, Oh My Posh or ble.sh):

\`\`\`bash
cp "$HOME/.bashrc.bak" "$HOME/.bashrc"
exec bash
\`\`\`

> **Security/operations note:** Inspect any command before running it. The remote theme and ble.sh source are third-party dependencies; for reproducible environments, pin known-good versions/commits rather than always pulling the latest \`main\`.

### References

- [Oh My Posh — Linux installation](https://ohmyposh.dev/docs/installation/linux)
- [Oh My Posh — Fonts](https://ohmyposh.dev/docs/installation/fonts)
- [Oh My Posh — Transient Prompt](https://ohmyposh.dev/docs/configuration/transient)
- [Oh My Posh — Themes](https://ohmyposh.dev/docs/themes)
- [ble.sh — upstream repository](https://github.com/akinomyoga/ble.sh)

---

## 🎯 Final Recommendations

I prefer Transient style!, then I add this lines on `.omp.json`:
```bash
  {
  "transient_prompt": {
    "background": "transparent",
    "foreground": "#ffffff",
    "template": "{{ .Shell }}> "
  }
}
```

- Keep this file updated and synced with your GitHub
- Use VSCode's cloud sync feature by signing in
- Store your `.omp.json` theme in a backup repo

---

> Created with ❤️ by [YourName] for developers who love having a clean and productive environment.


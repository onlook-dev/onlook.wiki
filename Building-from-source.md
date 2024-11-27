# Instructions

## Prerequesite:
We have similar depdencies requirements to VsCode. Follow the steps here: https://github.com/microsoft/vscode/wiki/How-to-Contribute#prerequisites

## Build
You can build and run Onlook from source. The steps are:

### 1. Install Bun 

Our preferred Node runtime is [Bun](https://bun.sh/) (better alternative to npm)

### 2. Clone the repo from GitHub

```bash
git clone https://github.com/onlook-dev/onlook.git
``` 

Linux/MacOS
```bash
curl -fsSL https://bun.sh/install | bash
```

Windows
```powershell
powershell -c "irm bun.sh/install.ps1 | iex"
```

### 3. Install dependencies

Navigate to the repo

```bash
cd onlook
```
Run install command
```
bun i
```

### 4. Run the app
```
bun dev
```

# Common issues

### 1. Windows fails to install node-pty dependencies

This may happen due to missing `windows-build-tools`. This should be included in the later [Node.js installer for Windows](https://nodejs.org/en/download/). [See more here](https://github.com/felixrieseberg/windows-build-tools?tab=readme-ov-file)

![image](https://github.com/user-attachments/assets/6c4b1ec9-37f1-4854-904e-395234be2ebb)

To install the dependency using Node.js ([source](https://stackoverflow.com/questions/70902056/installing-global-windows-build-tools-never-completes))
1. Go to [node-download-page](https://nodejs.org/en/download/)
2. Download LTS version for windows
3. Follow the installation instructions
4. When you got to this window, check the checkbox 

![image](https://github.com/user-attachments/assets/56c6802f-7758-40d9-b59b-0c65162d8741)

After the installation it will prompt you to this window, it will automatically download the necessary dependencies gyp-installation

![image](https://github.com/user-attachments/assets/e1089752-8ce0-4011-aac3-b48d7f843472)

Note: Even if you have Node installed, running the installation process and checking the box is crucial to get all the necessary depedencies.
# Instructions
You can build and run Onlook from source. The steps are:

### 1. Clone the repo from GitHub

```bash
git clone https://github.com/onlook-dev/onlook.git
``` 

### 2. Get Bun 

Our preferred Node runtime is [Bun](https://bun.sh/) (better alternative to npm)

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
 There are some gotchas outlined below:

### 1. Windows fails to install node-pty dependencies

This may happen due to missing `windows-build-tools`. This should be included in the later [Node.js installer for Windows](https://nodejs.org/en/download/). [See more here](https://github.com/felixrieseberg/windows-build-tools?tab=readme-ov-file)

![image](https://github.com/user-attachments/assets/6c4b1ec9-37f1-4854-904e-395234be2ebb)

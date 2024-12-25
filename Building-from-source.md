# Instructions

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
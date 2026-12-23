# ⚙️ Setup & Installation Guide

## 📌 Introduction

This guide explains how to set up and run the **PORTFOLIO-RAVI** project on your local machine, from cloning the repository to previewing changes in the browser.

Follow the steps in order. The whole process should take about 10 to 15 minutes on a fresh setup.

## 📋 Prerequisites

Install the following before you begin:

| Tool | Purpose | Recommended Version |
|---|---|---|
| [Node.js](https://nodejs.org/) | JavaScript runtime | LTS (18 or newer) |
| npm | Package manager (installed with Node.js) | 9 or newer |
| [Git](https://git-scm.com/) | Version control | Latest |
| [Visual Studio Code](https://code.visualstudio.com/) | Code editor | Latest |

## 📁 Project Information

- **Repository:** [PORTFOLIO-RAVI](https://github.com/RAVIxTREME/PORTFOLIO-RAVI)
- **Developer:** Ravi Bhosale
- **GitHub:** [@RAVIxTREME](https://github.com/RAVIxTREME)
- **Live Website:** [porfoliorx.vercel.app](https://porfoliorx.vercel.app)

## 🚀 Quick Start

### Step 1: Verify your tools

Open a terminal and check that everything is installed:

```bash
node --version
npm --version
git --version
```

If any command is not recognized, install that tool and restart your terminal.

### Step 2: Clone the repository

```bash
git clone https://github.com/RAVIxTREME/PORTFOLIO-RAVI.git
cd PORTFOLIO-RAVI
```

### Step 3: Open the project in VS Code

```bash
code .
```

Or open VS Code manually and select **File → Open Folder**.

### Step 4: Install dependencies

```bash
npm install
```

This downloads everything listed in `package.json` into a `node_modules` folder. It may take a minute.

### Step 5: Start the development server

```bash
npm run dev
```

Then open the address shown in the terminal, usually `http://localhost:5173` or `http://localhost:3000`.

> If `npm run dev` does not work, check the `scripts` section of `package.json` for the correct start command, such as `npm start`.

### Step 6: Build for production (optional)

```bash
npm run build
```

This creates an optimized version of the site in the output folder, usually `dist/` or `build/`. Use it to check for errors before deploying.

## 🧪 Verify the Setup

Your setup is working if:

- [ ] `npm install` finishes without errors
- [ ] `npm run dev` starts a local server
- [ ] The portfolio loads in your browser
- [ ] `npm run build` completes successfully

## 🛠️ Troubleshooting

| Problem | Likely Cause | Fix |
|---|---|---|
| `node` or `npm` not recognized | Node.js not installed or terminal not restarted | Install Node.js LTS and restart the terminal |
| `npm install` fails | Corrupted cache or wrong Node version | Run `npm cache clean --force`, then try again |
| Port already in use | Another app is using the port | Stop the other app or run `npm run dev -- --port 3001` |
| Blank page in browser | Build or runtime error | Check the terminal and the browser console (F12) for errors |
| Changes not showing | Browser cache | Hard refresh with `Ctrl + Shift + R` (Windows) or `Cmd + Shift + R` (Mac) |

## 🌍 Deployment

The live site is hosted on [Vercel](https://vercel.com/). To deploy changes:

1. Commit your changes:
   ```bash
   git add .
   git commit -m "Describe your change"
   ```
2. Push to GitHub:
   ```bash
   git push origin main
   ```
3. Vercel rebuilds and deploys automatically from the connected repository.

## 📝 Important Notes

- Follow the project's existing configuration and scripts in `package.json`.
- If environment variables are required, create a `.env` file locally and configure them according to the project's setup.
- Never commit private credentials, API keys, or secrets. Add `.env` to `.gitignore`.
- Keep dependencies updated and test changes locally before deploying.

---

**Maintained by Ravi Bhosale | RAVIxTREME**

*Think. Design. Build. Ship.*
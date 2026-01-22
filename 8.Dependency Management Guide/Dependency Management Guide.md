# Dependency Management Guide 🚀

This project follows a professional approach to maintaining a clean and modern codebase. We use specific tools to ensure our `package.json` remains lean and our libraries are up-to-date.

---

## 🛠️ Core Tools

### 1. depcheck
**Purpose:** Finds "Ghost Dependencies." It scans the entire project to identify packages that are listed in `package.json` but are not actually imported or used in the code.
* **Why:** Reduces `node_modules` bloat and minimizes potential security vulnerabilities.

### 2. npm-check-updates (ncu)
**Purpose:** Bypasses the version limits in `package.json` to find the **absolute latest stable versions** of your dependencies.
* **Why:** Keeps the project compatible with the latest browser features and security patches.

---

## 💻 Useful Commands

### Dependency Audit  (Finding Unused) depcheck
- [depcheck](https://www.npmjs.com/package/depcheck)
To see which packages you can safely remove:

``` bash
npm install -g depcheck
```

``` bash
npx depcheck
```

### Dependency Upgrading (Latest Versions) 
- [npm-check-updates](https://www.npmjs.com/package/npm-check-updates)
To check for updates without changing files:

``` bash 
npm install -g npm-check-updates
```

```bash
npx npm-check-updates
```

Checking package.json
``` bash 
 ncu
```

### Upgrading package.json
```bash 
ncu -u
```

### Check global package
``` bash
ncu -g
```



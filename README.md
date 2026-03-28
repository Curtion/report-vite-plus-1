# Issue Reproduction

## Env

Windows Powershell 7.6.0
VS Code 1.113.0
Vite Plus v0.1.14
PNPM 10.28.0

## Issue

After starting the development command in the VS Code integrated terminal on Windows, pressing `Ctrl+C` to stop the process causes the terminal to behave abnormally.

Common symptoms:

- Terminal input becomes sluggish or freezes
- Backspace behaves incorrectly and shows `^H`
- `Ctrl+C` is echoed incorrectly and shows `^C`

## Commands That Reproduce the Issue

Run the following commands in the project root directory, wait for the dev server to start, then press `Ctrl+C` once:

```powershell
vp run dev
pnpm run dev
npm run dev
```

## Commands That Do Not Reproduce the Issue

```powershell
bun run dev
.\node_modules\.bin\vite.CMD
.\node_modules\.bin\vite.ps1
C:\Users\Curtion\Desktop\node-v24.14.1-win-x64\npm.cmd run dev
C:\Users\Curtion\Desktop\node-v24.14.1-win-x64\npm.ps1 run dev
```

---

## 中文说明

### 问题

在 Windows 的 VS Code 集成终端中启动开发命令后，按 `Ctrl+C` 结束进程，终端会出现异常。

常见现象：

- 终端输入卡顿或卡死
- 退格键异常，显示 `^H`
- `Ctrl+C` 显示异常，出现 `^C`

### 可以复现的命令

在项目根目录执行以下命令，等待服务启动后按一次 `Ctrl+C`：

```powershell
vp run dev
pnpm run dev
npm run dev
```

### 不复现的命令

```powershell
bun run dev
.\node_modules\.bin\vite.CMD
.\node_modules\.bin\vite.ps1
C:\Users\Curtion\Desktop\node-v24.14.1-win-x64\npm.cmd run dev
C:\Users\Curtion\Desktop\node-v24.14.1-win-x64\npm.ps1 run dev
```

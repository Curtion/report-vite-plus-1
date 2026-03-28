# REPRO

## 问题

在 Windows 的 VS Code 集成终端中启动开发命令后，按 `Ctrl+C` 结束进程，终端会出现异常。

常见现象：

- 终端输入卡顿或卡死
- 退格键异常，显示 `^H`
- `Ctrl+C` 显示异常，出现 `^C`
- 有时会出现 `Terminate batch job (Y/N)?`

## 可以复现的命令

在项目根目录执行以下命令，等待服务启动后按一次 `Ctrl+C`：

```powershell
vp run dev
pnpm run dev
npm run dev
```

## 不复现的命令

```powershell
bun run dev
.\node_modules\.bin\vite.CMD
.\node_modules\.bin\vite.ps1
C:\Users\Curtion\Desktop\node-v24.14.1-win-x64\npm.cmd run dev
C:\Users\Curtion\Desktop\node-v24.14.1-win-x64\npm.ps1 run dev
```

## 备注

当前怀疑问题和 `vite-plugins/electron.ts` 的 Electron 子进程启动方式，以及 `run dev` 这类任务运行链路有关。

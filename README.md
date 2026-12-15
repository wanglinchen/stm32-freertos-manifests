# stm32-freertos-manifests

STM32F429 + FreeRTOS 双镜像工程的 [repo](https://gerrit.googlesource.com/git-repo/) 清单仓库。

> 工程入口页 / 仓库总览：https://github.com/wanglinchen/stm32-freertos

## 工作区结构

| 路径 | 仓库 | 说明 |
| --- | --- | --- |
| `boot/` | stm32-freertos-boot | Bootloader 镜像（apl / bsl / fml / project / scripts / tools） |
| `runtime/` | stm32-freertos-runtime | 应用镜像（apl / bsl / fml / hal / osl / project / scripts / tools） |
| `docs/` | stm32-freertos-docs | boot 与 runtime 共享文档（架构 / 协议 / 硬件 / 评审） |
| `workspace/` | stm32-freertos-workspace | VS Code 多根工作区配置（`demo-project.code-workspace`） |

## 拉取工作区

```bash
mkdir stm32-freertos && cd stm32-freertos
repo init -u git@github.com:wanglinchen/stm32-freertos-manifests.git -b main
repo sync -j4
```

Windows 上如果没开「开发者模式」，`repo init` 建 `.git` 符号链接时会失败（`PermissionError: 客户端没有所需的特权`），因为
repo 默认用符号链接把各项目的 `.git` 指向 `.repo/projects/`。

推荐做法：设置 → 隐私和安全性 → 开发者选项 → 打开「开发人员模式」，之后按上面的命令直接 init 即可。

无法开开发者模式时的降级做法（本机采用）：

```bash
# 1) 让每个项目自带 .git 目录，不再用符号链接
repo init -u git@github.com:wanglinchen/stm32-freertos-manifests.git -b main --use-local-gitdirs
```

但 `--use-local-gitdirs` 只覆盖普通项目，manifest 仓库 `.repo/manifests/.git` 仍走符号链接，
需要在 repo 源码 `project.py::_createDotGit()` 的 `platform_utils.symlink(...)` 外层加一个
`OSError errno==1` 时改用 `cmd /c mklink /J`（目录联接不需要任何特权）的回退分支。

国内网络访问 gerrit.googlesource.com 会超时，用镜像：

```bash
export REPO_URL=https://mirrors.tuna.tsinghua.edu.cn/git/git-repo   # bash
$env:REPO_URL='https://mirrors.tuna.tsinghua.edu.cn/git/git-repo'   # PowerShell
```

## 常用命令

```bash
repo status                          # 各子仓库改动概览
repo forall -c 'git status -s'
repo start <feature> --all           # 所有仓库同时开分支
repo sync -j4                        # 更新所有仓库
```

## 提交与推送

清单里的 remote 名为 `github`（不是 `origin`），推送时显式指定：

```bash
cd boot && git push github main
repo forall -c 'git push github HEAD:main'
```

`repo upload` 面向 Gerrit，本项目不走代码评审流程，直接用 `git push`。

### 双远端：GitHub + 本地裸库

每个项目配置了两个目的地，`git push github main` 会**同时**推到两边：

| 远端 | 地址 |
| --- | --- |
| `github` | `ssh://git@github.com/wanglinchen/<repo>` |
| `server` | `file:///D:/Users/Server/stm32-freertos/<repo>.git`（裸库） |

实现方式是给 `github` 挂两个 `pushurl`：

```bash
git config --add remote.github.pushurl ssh://git@github.com/wanglinchen/<repo>
git config --add remote.github.pushurl file:///D:/Users/Server/stm32-freertos/<repo>.git
git remote add server file:///D:/Users/Server/stm32-freertos/<repo>.git   # 只用于本地快速 fetch
```

只想推本地（GitHub 不通时）：`git push server main`。

### 本地裸库模式

`local.xml` 把 fetch 指到 `D:\Users\Server\stm32-freertos`，不碰网络也能拉起完整工作区：

```bash
repo init -u file:///D:/Users/Server/stm32-freertos/stm32-freertos-manifests.git -b main -m local.xml
repo sync -j4
```

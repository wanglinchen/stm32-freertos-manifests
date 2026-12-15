# stm32-freertos-manifests

STM32F429 + FreeRTOS 双镜像工程的 [repo](https://gerrit.googlesource.com/git-repo/) 清单仓库。

## 工作区结构

| 路径 | 仓库 | 说明 |
| --- | --- | --- |
| `boot/` | stm32-freertos-boot | Bootloader 镜像（apl / bsl / fml / project / scripts / tools） |
| `runtime/` | stm32-freertos-runtime | 应用镜像（apl / bsl / fml / hal / osl / project / scripts / tools） |

## 拉取工作区

```bash
mkdir stm32-freertos && cd stm32-freertos
repo init -u git@github.com:wanglinchen/stm32-freertos-manifests.git -b main
repo sync -j4
```

## 常用命令

```bash
repo status                 # 各子仓库改动概览
repo forall -c 'git status -s'
repo start <feature> --all  # 各仓库同时开分支
repo upload                 # 走 GitHub 时改用 repo forall -c 'git push'
```
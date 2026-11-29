# VS Code 开发 STM32 现代极客流完整指南（Windows）

> **STM32CubeMX + CMake + Ninja + Arm GNU Toolchain + clangd + OpenOCD + Cortex-Debug（DAP-Link）**

![Platform](https://img.shields.io/badge/OS-Windows%2010%2F11-0078D6?style=flat-square&logo=windows)
![Editor](https://img.shields.io/badge/IDE-VS%20Code-007ACC?style=flat-square&logo=visualstudiocode)
![Build](https://img.shields.io/badge/Build-CMake%20%2B%20Ninja-064F8C?style=flat-square&logo=cmake)
![Compiler](https://img.shields.io/badge/Toolchain-Arm%20GNU%20GCC-0091BD?style=flat-square)
![Debugger](https://img.shields.io/badge/Debug-DAP--Link%20%2B%20OpenOCD-2EA44F?style=flat-square)

一套**完全脱离 Keil / CubeIDE**、基于现代开源工具链的 STM32 开发环境搭建与实战指南。

相比早年网上的“MinGW + 手改 Makefile + 微软 C/C++ 插件”老教程，本方案全面升级为：
* **工程生成**：`STM32CubeMX 6.11+` 原生生成 `CMake` + `CMakePresets.json`，CubeMX 重新生成代码**不再覆盖**用户自定义构建配置。
* **极速构建**：`CMake + Ninja` 替代传统 `MinGW make`，无需安装庞大的 MinGW-w64，增量编译毫秒级响应。
* **零红线代码提示**：`clangd` 读取 `compile_commands.json` 并通过 `--query-driver` 自动提取交叉编译器头文件，彻底告别满屏假红波浪线。
* **一键烧录与调试**：`Ctrl + Shift + B` 选择「只编译」或「编译并烧录」，`F5` 直接断点调试并实时查看外设寄存器（SVD）。

![VS Code 现代 STM32 开发环境全景指南](docs/images/overview.jpg)

---

## 目录

- [一、整体架构与工作流](#一整体架构与工作流)
- [二、安装前准备与目录规划](#二安装前准备与目录规划)
- [三、第 1 步：安装 VS Code 必备插件（3 件套）](#三第-1-步安装-vs-code-必备插件3-件套)
- [四、第 2 步：一键安装命令行工具链（winget）](#四第-2-步一键安装命令行工具链winget)
- [五、第 3 步：安装 clangd 语言服务器](#五第-3-步安装-clangd-语言服务器)
- [六、第 4 步：安装与配置 STM32CubeMX](#六第-4-步安装与配置-stm32cubemx)
- [七、第 5 步：用 CubeMX 生成最小测试工程](#七第-5-步用-cubemx-生成最小测试工程)
- [八、第 6 步：接入 VS Code（4 个核心配置文件）](#八第-6-步接入-vs-code4-个核心配置文件)
- [九、第 7 步：DAP-Link 接线、编译、烧录与调试](#九第-7-步dap-link-接线编译烧录与调试)
- [十、常见坑与排查指南](#十常见坑与排查指南)
- [十一、附录：每个安装的工具分别是干什么的？](#十一附录每个安装的工具分别是干什么的)
- [进阶规范：STM32CubeMX + FreeRTOS 三层架构（BSP / Mode / App）与 AI 代码生成指南](docs/STM32_FREERTOS_THREE_LAYER_GUIDE.md)

---

## 一、整体架构与工作流

下面两张图分别展示了**从配置芯片到上板运行的数据流**，以及 **VS Code 插件与底层工具的分工关系**：

```mermaid
flowchart LR
    A["STM32CubeMX<br/>图形化配引脚与时钟"] -->|"生成源码 + CMakeLists.txt<br/>+ CMakePresets.json"| B["CMake + Ninja<br/>生成并执行构建"]
    B -->|"导出 compile_commands.json"| C["clangd<br/>代码补全 / 跳转 / 查错"]
    B -->|"调用 arm-none-eabi-gcc"| D["固件产物<br/>test.elf / .map"]
    D -->|"Ctrl+Shift+B 一键烧录"| E["OpenOCD<br/>program verify reset"]
    D -->|"F5 断点调试"| F["Cortex-Debug + GDB<br/>+ SVD 寄存器视图"]
    E -->|"SWD 协议"| G["DAP-Link 硬件调试器"]
    F -->|"SWD 协议"| G
    G --> H["STM32 开发板"]
```

```mermaid
flowchart TD
    subgraph VSCode["VS Code 编辑器层 (只负责界面与调度)"]
        P1["CMake Tools 插件"]
        P2["clangd 插件"]
        P3["Cortex-Debug 插件"]
    end

    subgraph Backend["本地命令行引擎层 (D:\\Tools\\)"]
        T1["cmake.exe + ninja.exe"]
        T2["arm-none-eabi-gcc.exe"]
        T3["clangd.exe"]
        T4["arm-none-eabi-gdb.exe + openocd.exe"]
    end

    P1 -->|"配置与触发编译"| T1
    T1 -->|"交叉编译链接"| T2
    P2 -->|"语言服务协议 LSP"| T3
    T3 -->|"--query-driver 提取内置头文件"| T2
    P3 -->|"调试控制 DAP"| T4
```

---

## 二、安装前准备与目录规划

> [!IMPORTANT]
> **路径铁律**：所有工具安装路径、CubeMX 固件库路径以及工程目录，**必须全部使用纯英文且不含空格**（例如 `D:\Tools\...`、`E:\ST\...`）。路径里带中文或空格极易导致 OpenOCD、CMake 或 GCC 报莫名其妙的错误。

推荐统一规划如下目录结构（以 `D:\` 存放工具、`E:\` 存放工程为例，可按个人磁盘调整）：

```text
D:\
├── Tools\
│   ├── arm-gnu-toolchain\   # Arm GCC 交叉编译器与 GDB
│   ├── cmake\               # CMake 构建工具
│   ├── ninja\               # Ninja 极速构建器
│   ├── openocd\             # OpenOCD 烧录与调试服务端
│   ├── clangd\              # clangd 语言服务器
│   └── svd\                 # 芯片外设寄存器描述文件 (.svd)
└── ST\
    ├── STM32CubeMX\         # STM32CubeMX 软件本体
    └── Repository\          # STM32 HAL 固件库下载缓存目录（省 C 盘空间）
```

---

## 三、第 1 步：安装 VS Code 必备插件（3 件套）

打开 PowerShell 终端，直接运行以下三条命令安装核心扩展（也可以在 VS Code 扩展商店搜索对应 ID 安装）：

```powershell
code --install-extension ms-vscode.cmake-tools
code --install-extension llvm-vs-code-extensions.vscode-clangd
code --install-extension marus25.cortex-debug
```

---

## 四、第 2 步：一键安装命令行工具链（winget）

Windows 10/11 自带 `winget` 包管理器。以普通权限打开 PowerShell，依次执行以下命令安装四大底层工具：

```powershell
New-Item -ItemType Directory -Path "D:\Tools" -Force | Out-Null

# 1. 安装 Arm GNU Toolchain（交叉编译器 + GDB）
winget install --id Arm.GnuArmEmbeddedToolchain --exact --location "D:\Tools\arm-gnu-toolchain" --accept-package-agreements --accept-source-agreements

# 2. 安装 CMake
winget install --id Kitware.CMake --exact --location "D:\Tools\cmake" --accept-package-agreements --accept-source-agreements

# 3. 安装 Ninja
winget install --id Ninja-build.Ninja --exact --location "D:\Tools\ninja" --accept-package-agreements --accept-source-agreements

# 4. 安装 OpenOCD（xPack 维护版，对 CMSIS-DAP/DAP-Link 支持完善）
winget install --id xpack-dev-tools.openocd-xpack --exact --location "D:\Tools\openocd" --accept-package-agreements --accept-source-agreements
```

<details>
<summary>如果命令行不会自动刷新 PATH，点击展开手动检查与补齐方法</summary>

1. 以上命令安装时通常会自动将对应 `bin` 目录写入当前用户 `PATH`；
2. 若新开终端后找不到某个命令，可在 PowerShell 中检查并补齐用户 `PATH`：
   ```powershell
   [Environment]::GetEnvironmentVariable('Path', 'User') -split ';'
   ```
   确认包含以下四个路径（版本号以实际下载文件夹为准）：
   * `D:\Tools\arm-gnu-toolchain\bin`
   * `D:\Tools\cmake\cmake-4.4.4-windows-x86_64\bin`
   * `D:\Tools\ninja`
   * `D:\Tools\openocd\xpack-openocd-0.12.0-7\bin`

</details>

---

## 五、第 3 步：安装 clangd 语言服务器

在 PowerShell 中执行以下命令，从 GitHub Release 下载预编译的 Windows 版 `clangd` 并解压到 `D:\Tools\clangd`（约 28 MB），同时自动添加到用户 `PATH`：

```powershell
New-Item -ItemType Directory -Path "D:\Tools\clangd" -Force | Out-Null

# 下载官方 Windows 版 clangd（可到 https://github.com/clangd/clangd/releases 查看最新版本号）
$ver = "23.1.0"
$zipPath = "D:\Tools\clangd\clangd-windows-$ver.zip"
curl.exe -L --fail --retry 3 -o $zipPath "https://github.com/clangd/clangd/releases/download/$ver/clangd-windows-$ver.zip"

# 解压并清理压缩包
Expand-Archive -Path $zipPath -DestinationPath "D:\Tools\clangd" -Force
Remove-Item $zipPath -Force

# 自动将 bin 目录写入用户 PATH
$binDir = (Get-ChildItem "D:\Tools\clangd" -Recurse -Filter "clangd.exe" | Select-Object -First 1).Directory.FullName
$userPath = [Environment]::GetEnvironmentVariable('Path', 'User')
$parts = $userPath -split ';' | Where-Object { $_ -ne '' }
if ($parts -notcontains $binDir) {
  [Environment]::SetEnvironmentVariable('Path', (($parts + $binDir) -join ';'), 'User')
}
```

### 验证全部命令行工具是否就位

**新开一个 PowerShell 窗口**，运行以下验证命令，全部能打印版本号即说明环境安装成功：

```powershell
arm-none-eabi-gcc --version
arm-none-eabi-gdb --version
cmake --version
ninja --version
openocd --version
clangd --version
```

> [!IMPORTANT]
> **全部装完后，请务必彻底关闭并重启一次 VS Code**，否则已经打开的 VS Code 窗口读取不到刚才更新的 `PATH` 环境变量。

---

## 六、第 4 步：安装与配置 STM32CubeMX

1. **下载安装**：前往 ST 官网下载 Windows 版 **STM32CubeMX**（需登录免费 ST 账号或填写邮箱接收下载链接）：
   * 下载页：<https://www.st.com/en/development-tools/stm32cubemx.html>
   * 解压压缩包后双击 `.exe` 安装，路径推荐设为 **`D:\ST\STM32CubeMX`**。
2. **修改固件库存放目录（强烈建议，避免占满 C 盘）**：
   * 打开 STM32CubeMX，先停在主页（**不要打开任何工程**）。
   * 若刚启动时弹出 `The Updater is already in use and checking the server`，等 **15～30 秒** 让它完成后台初始化检查。
   * 点击顶部菜单 **`Help` → `Connection & Updates`**（快捷键 `Alt + S`，旧版叫 `Updater Settings`）。
   * 在 **`Updater Settings`** 标签页下，将 **`Repository Folder`** 改为 **`D:\ST\Repository`**，点击 **`OK`** 保存。

---

## 七、第 5 步：用 CubeMX 生成最小测试工程

以最经典的最小系统板 **`STM32F103C8T6`**（接好 8 MHz 外部晶振、`PA7` 接 LED）为例：

1. **选择芯片**：主页点击 **`ACCESS TO MCU SELECTOR`** → 搜索 **`STM32F103C8T6`** → 双击或点击右上角 **`Start Project`**。
   *(注：`STM32F103C8T6` 与 `STM32F103C8T6TR` 硬件完全一致，`TR` 仅代表工厂卷带包装。)*
2. **开启 SWD 调试口（必选，防锁死）**：
   * 左侧 `Pinout & Configuration` → `System Core` → **`SYS`** → `Debug` 选择 **`Serial Wire`**（对应启用 `PA13/SWDIO` 与 `PA14/SWCLK`）。
3. **配置外设与时钟**：
   * 在芯片引脚图上点击目标引脚（如 `PA7` 或 `PC13`）设为 **`GPIO_Output`**；
   * 若板载有 8 MHz 外部晶振，可在 `RCC` → `High Speed Clock (HSE)` 选 **`Crystal/Ceramic Resonator`**，并在 `Clock Configuration` 配到 72 MHz（测试阶段不配外部晶振直接用默认内部 HSI 时钟也可以）。
4. **配置工程导出参数**：
   * 切到顶部 **`Project Manager`** → **`Project`**：
     * `Project Name`：填入英文工程名（如 `test`）
     * `Project Location`：选择纯英文无空格路径（如 `E:\ST`）
     * `Toolchain / IDE`：务必改为 **`CMake`**
   * 切到左侧 **`Code Generator`**：
     * 建议勾选 **`Copy only the necessary library files`**（只拷贝用到的 HAL 驱动文件，工程更轻量）；
     * 保持勾选 `Generate peripheral initialization as a pair of '.c/.h' files per peripheral` 与 `Keep User Code when re-generating`。
5. **生成代码**：点击右上角 **`GENERATE CODE`**（首次使用该系列芯片会自动下载对应的 HAL 固件包到 `D:\ST\Repository`）。

### 认识 CubeMX 生成的目录结构与修改边界

```text
test/
├── CMakeLists.txt             # 【可自由修改】CubeMX 只生成一次，后续不会覆盖
├── CMakePresets.json          # 预设 Debug / Release 构建配置（使用 Ninja）
├── STM32F103xx_FLASH.ld       # 链接脚本
├── startup_stm32f103xb.s      # 启动汇编文件
├── test.ioc                   # CubeMX 配置文件
├── cmake/
│   ├── gcc-arm-none-eabi.cmake
│   └── stm32cubemx/
│       └── CMakeLists.txt     # 【禁止手动修改】每次点 GENERATE CODE 都会被覆盖！
├── Core/                      # 用户代码区（在 /* USER CODE BEGIN ... */ 块内写代码）
└── Drivers/                   # CMSIS 与 HAL 驱动库
```

---

## 八、第 6 步：接入 VS Code（4 个核心配置文件）

### 准备 SVD 外设寄存器描述文件（可选，用于调试看寄存器）

`.svd` 是芯片厂商提供的纯 XML 描述文件，仅用于在调试时把内存地址翻译成 `GPIOA`、`RCC` 等可读寄存器名称（不配置也不影响编译、烧录和打断点）。

* **获取方式**：可从 ST 官网芯片页面下载 CAD Resources、GitHub 开源仓库 `cmsis-svd-data`，或从对应芯片 CMSIS Pack 解压取得；
* 建议统一放到 `D:\Tools\svd\`（例如 `D:\Tools\svd\STM32F103xx.svd`），完全独立管理。

### 在工程根目录放入以下 4 个配置文件

#### 1. `.clangd`（解决交叉编译器系统头文件查找）

```yaml
CompileFlags:
  BuiltinHeaders: QueryDriver
Diagnostics:
  UnusedIncludes: None
```

#### 2. `.vscode/settings.json`（对接 CMakePresets 与 clangd）

```json
{
  "cmake.configureOnOpen": true,
  "cmake.useCMakePresets": "always",
  "clangd.arguments": [
    "--background-index",
    "--compile-commands-dir=${workspaceFolder}/build/Debug",
    "--query-driver=D:/Tools/arm-gnu-toolchain/bin/arm-none-eabi-*.exe"
  ]
}
```

#### 3. `.vscode/launch.json`（`F5` DAP-Link + OpenOCD 断点调试）

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "STM32 Debug (DAP-Link / OpenOCD)",
      "type": "cortex-debug",
      "request": "launch",
      "servertype": "openocd",
      "cwd": "${workspaceFolder}",
      "executable": "${command:cmake.launchTargetPath}",
      "interface": "swd",
      "configFiles": [
        "interface/cmsis-dap.cfg",
        "target/stm32f1x.cfg"
      ],
      "runToEntryPoint": "main",
      "svdFile": "D:/Tools/svd/STM32F103xx.svd"
    }
  ]
}
```

> [!NOTE]
> 如果你用的是其他系列芯片，只需把 `target/stm32f1x.cfg` 和 `svdFile` 替换成对应系列即可（例如 `stm32f4x.cfg`、`stm32g4x.cfg`、`stm32h7x.cfg`）。

#### 4. `.vscode/tasks.json`（`Ctrl+Shift+B` 一键「只编译」或「编译并烧录」）

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "STM32: 只编译 (Build)",
      "type": "shell",
      "command": "if (!(Test-Path 'build/Debug/build.ninja')) { cmake --preset Debug; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE } }; cmake --build --preset Debug",
      "options": {
        "cwd": "${workspaceFolder}",
        "shell": {
          "executable": "powershell.exe",
          "args": ["-NoProfile", "-Command"]
        }
      },
      "problemMatcher": [],
      "group": "build",
      "presentation": {
        "reveal": "always",
        "panel": "shared",
        "clear": true
      }
    },
    {
      "label": "STM32: 编译并烧录 (Build & Flash)",
      "type": "process",
      "command": "openocd",
      "args": [
        "-f",
        "interface/cmsis-dap.cfg",
        "-c",
        "transport select swd",
        "-f",
        "target/stm32f1x.cfg",
        "-c",
        "program build/Debug/test.elf verify reset exit"
      ],
      "options": {
        "cwd": "${workspaceFolder}"
      },
      "dependsOn": ["STM32: 只编译 (Build)"],
      "dependsOrder": "sequence",
      "problemMatcher": [],
      "group": "build",
      "presentation": {
        "reveal": "always",
        "panel": "shared"
      }
    }
  ]
}
```

> [!IMPORTANT]
> 请将上面 `tasks.json` 中的 `build/Debug/test.elf` 改成你自己的工程目标名（即 `CMakeLists.txt` 里 `set(CMAKE_PROJECT_NAME ...)` 的名字）。

---

## 九、第 7 步：DAP-Link 接线、编译、烧录与调试

### 1. 硬件接线图

```mermaid
flowchart LR
    subgraph DAPLink["DAP-Link 调试器"]
        D1["SWDIO"]
        D2["SWCLK"]
        D3["GND"]
        D4["3V3 (仅在板子无独立供电时接)"]
    end

    subgraph Board["STM32 最小系统板"]
        B1["SWDIO / PA13"]
        B2["SWCLK / PA14"]
        B3["GND"]
        B4["3V3"]
    end

    D1 ---|"数据线"| B1
    D2 ---|"时钟线"| B2
    D3 ---|"必须共地"| B3
    D4 -.->|"供电二选一"| B4
```

> [!CAUTION]
> **供电二选一原则**：如果 STM32 开发板已经插了自带的 USB 线供电，**只接 `SWDIO`、`SWCLK`、`GND` 三根线**即可，不要同时把 DAP-Link 的 `3V3` 也怼上去，避免两边电源冲突。

### 2. 打开工程与写测试代码

1. 用重启后的 VS Code 打开工程文件夹（弹出 **“是否信任此文件夹的作者”** 时务必点击 **“是，我信任”**）。
2. 在 `Core/Src/main.c` 的 `while (1)` 循环内 `/* USER CODE BEGIN 3 */` 下方加入测试代码（以 `PA7` 为例）：
   ```c
   HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_7);
   HAL_Delay(500);
   ```

### 3. 三种常用操作方式

| 需求场景 | 操作方式 | 说明 |
| :--- | :--- | :--- |
| **只编译不烧录** | 按 `Ctrl + Shift + B` → 选 **`STM32: 只编译 (Build)`** | 仅增量编译生成 `.elf`，若源码没改会提示 `ninja: no work to do.` |
| **编译并直接烧录运行** | 按 `Ctrl + Shift + B` → 选 **`STM32: 编译并烧录 (Build & Flash)`** | 编译成功后自动调用 OpenOCD 烧写、校验并复位运行 |
| **断点调试与看寄存器** | 按 **`F5`** | 自动烧录并停在 `main()` 入口，可打断点、单步、查看左侧 `CORTEX PERIPHERALS` 寄存器 |

<details>
<summary>如果你习惯在终端手工执行命令，点击展开常用指令</summary>

```powershell
# 1. 初次配置 CMake（会生成 build/Debug/compile_commands.json）
cmake --preset Debug

# 2. 增量编译
cmake --build --preset Debug

# 3. 通过 DAP-Link 烧录并复位运行
openocd -f interface/cmsis-dap.cfg -c "transport select swd" -f target/stm32f1x.cfg -c "program build/Debug/test.elf verify reset exit"
```

</details>

---

## 十、常见坑与排查指南

```mermaid
flowchart TD
    Q["遇到问题?"] --> A["编辑器满屏红线报错"]
    Q --> B["烧录报 unable to find CMSIS-DAP"]
    Q --> C["烧录报 UNEXPECTED idcode"]
    Q --> D["编译极慢或文件被占用"]

    A --> A1["1. 确认点击了'信任此工作区'<br/>2. 运行过 cmake --preset Debug 生成 compile_commands.json<br/>3. 按 Ctrl+Shift+P 运行 clangd: Restart language server"]
    B --> B1["1. 换一根支持数据传输的 USB 线<br/>2. 检查设备管理器是否有 HID/CMSIS-DAP 设备"]
    C --> C1["国产兼容 F103 芯片 IDCODE 与 ST 不同<br/>在 target 脚本前或配置中放宽/指定 CPUTAPID"]
    D --> D1["将 D:\\Tools\\ 和工程 build\\ 目录加入<br/>Windows Defender 杀毒软件排除项"]
```

1. **打开后 `main.c` 出现红线报错怎么办？**
   * 检查是否先运行过一次编译（确保 `build/Debug/compile_commands.json` 已生成）；
   * 如果是先打开的 VS Code 后放的 `.vscode/settings.json`，按 **`Ctrl + Shift + P`** 运行 **`clangd: Restart language server`** 重启语言服务即可消除。
2. **编译提示 `ninja: no work to do.`**
   * 这是正常提示，表示上次编译后源码没有改动，Ninja 自动跳过冗余编译。
3. **之前没配 `Serial Wire` 导致芯片锁死连不上怎么办？**
   * 按住板子上的 **`RESET` 键**不要松，点击烧录的瞬间松开 `RESET`（或把 `BOOT0` 跳线帽接到 `1` 上电后再烧录覆盖正常程序）。
4. **Windows 下编译速度变慢或偶发 `Permission denied`**
   * Windows Defender 实时扫描 `.o` / `.d` 中间文件会导致卡顿和锁文件，将 `D:\Tools\` 和工程的 `build\` 目录加入 Windows 安全中心排除项即可。

---

## 十一、附录：每个安装的工具分别是干什么的？

很多新手照着教程装完一堆软件后还是一头雾水。把它们按**“编辑器界面”、“工程生成”、“编译构建”、“代码提示”、“烧录调试”**五个角色拆开看，就完全通透了：

| 工具 / 插件名称 | 所属角色 | 它具体干什么？（通俗理解） |
| :--- | :--- | :--- |
| **Visual Studio Code (VS Code)** | 代码编辑器（外壳） | 只负责提供写代码的界面、窗口、终端和插件生态。**它本身既不能编译 C 代码，也不能直接烧录单片机**，全靠插件去调度底层的命令行工具干活。 |
| **STM32CubeMX** | 图形化代码生成器 | ST 官方的“脚手架工具”。用来点选芯片引脚、配置外设参数、拉时钟树，然后自动吐出 HAL 库初始化代码、`STM32F103xx_FLASH.ld` 链接脚本和 `CMakeLists.txt` 工程骨架。 |
| **Arm GNU Toolchain (`arm-none-eabi-gcc` 等)** | 交叉编译器与工具箱（核心引擎） | **真正把 C 代码变成单片机机器码的工具**。电脑的 x86 编译器编不出 ARM 芯片能跑的程序，必须用这种“在 Windows 上编译出 ARM 裸机代码（`none-eabi`）”的交叉编译器。套件里还顺带包含：<br>• `arm-none-eabi-gdb`：调试器客户端<br>• `arm-none-eabi-objcopy`：把 `.elf` 转成 `.hex` / `.bin`<br>• `arm-none-eabi-size`：统计 Flash 和 RAM 占用大小 |
| **CMake (`cmake.exe`)** | 跨平台构建规则生成器（总管） | 读懂你项目里的 `CMakeLists.txt` 和 `CMakePresets.json`，搞清楚有哪些 `.c` 文件、头文件目录和宏定义，然后翻译成 `Ninja` 能直接执行的构建脚本，并顺便生成给 `clangd` 看的 `compile_commands.json`。 |
| **Ninja (`ninja.exe`)** | 高速构建执行器（包工头） | 根据 CMake 算出来的依赖关系，**真正调度多线程去调用 `arm-none-eabi-gcc` 编译各个文件**。比传统老教程里的 `MinGW make.exe` 启动更快、增量编译更猛，而且不依赖庞大的 MinGW 环境。 |
| **VS Code 插件：`CMake Tools`** | CMake 遥控器 | 只是 VS Code 里的按钮面板和状态栏（比如切换 `Debug/Release` 预设、底部点 `Build`）。点击它时，后台实质是在帮你运行 `cmake.exe` 和 `ninja.exe`（这就是为什么装了插件还得装 `cmake.exe`）。 |
| **`clangd.exe` + `clangd` 插件** | 现代 C/C++ 语言大脑 | `clangd.exe` 是后台语言服务器，VS Code 插件负责把代码发给它分析。它直接读取 `compile_commands.json`，提供比传统插件快得多、准得多的**跳转到定义、自动补全、重命名和实时语法查错**。 |
| **OpenOCD (`openocd.exe`)** | 硬件通信翻译官（GDB Server） | 电脑 USB 口和单片机之间隔着 **DAP-Link**。OpenOCD 负责通过 USB 跟 DAP-Link 对话、把 SWD 时序转换成芯片能听懂的读写操作：既能直接把 `.elf` 烧录进 Flash，也能在本地开一个网络端口等着 `arm-none-eabi-gdb` 连上来做断点调试。 |
| **VS Code 插件：`Cortex-Debug`** | ARM 调试控制台 | VS Code 里的调试图形界面。当你按 `F5` 时，它会帮你启动 `OpenOCD` 和 `arm-none-eabi-gdb`，并把堆栈、变量、断点以及外设寄存器图形化地展示在 VS Code 侧边栏里。 |
| **`.svd` 文件** | 芯片外设寄存器说明书 | 一份纯 XML 数据文档，告诉 `Cortex-Debug` 每个外设寄存器（如 `GPIOA->ODR`、`RCC->CR`）在内存里的具体地址和每一位的含义。没有它照样能正常调试 C 变量，有了它才能在侧边栏直观查看和修改寄存器。 |
| **DAP-Link (CMSIS-DAP)** | 物理硬件下载器 | 插在电脑和 STM32 开发板之间的那根小硬件棒，负责把电脑发来的 USB 数据转成芯片引脚上的 **SWD（`SWDIO` + `SWCLK`）电信号**。 |

---

## 十二、进阶延伸：FreeRTOS 三层架构规范与 AI 提示词模板

当环境搭通后，如果你想直接套用一套带 **CubeMX 配置细则 + `BSP → Mode → App` 严格分层 + 静态多实例表 + 软件看门狗（Daemon）+ 可复制给 AI 的提示词模板** 的标准工程规范，请继续查看：

👉 **[STM32CubeMX + FreeRTOS 三层架构工程搭建规范与 AI 生成指南](docs/STM32_FREERTOS_THREE_LAYER_GUIDE.md)**

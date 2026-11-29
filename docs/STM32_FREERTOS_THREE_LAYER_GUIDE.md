# STM32CubeMX + FreeRTOS 三层架构工程搭建规范与 AI 生成指南

> 配合仓库主教程 [README.md](../README.md) 使用。
> 本文档总结自实测通过的 `STM32F103C8T6 + CubeMX 6.18.1 + CMake + Ninja + Arm GCC + clangd + OpenOCD + FreeRTOS` 三层架构工程，既可作为**人工手动搭建参考**，也可直接作为**发给 AI 编程助手的标准化提示词（Prompt）与代码规范**。

---

## 目录

- [一、CubeMX 建立工程标准规范](#一cubemx-建立工程标准规范)
- [二、构建系统与 VS Code 接入规范（CMake + clangd + OpenOCD）](#二构建系统与-vs-code-接入规范cmake--clangd--openocd)
- [三、三层代码架构与严格层级边界](#三三层代码架构与严格层级边界)
- [四、各层编码书写规范（核心约束）](#四各层编码书写规范核心约束)
- [五、下一次直接发给 AI 的提示词模板（复制即用）](#五下一次直接发给-ai-的提示词模板复制即用)
- [六、交付前自动化验证清单](#六交付前自动化验证清单)

---

## 一、CubeMX 建立工程标准规范

新建或修改 `.ioc` 时，务必遵守以下配置，后续生成的代码才能无缝对接本架构：

### 1. 基础系统与时钟
* **`SYS -> Debug`**：必须选择 **`Serial Wire`**（开启 SWDIO / SWCLK，防止芯片锁死）。
* **`SYS -> Timebase Source`**：只要启用了 FreeRTOS，**必须从 `SysTick` 改为独立硬件定时器**（例如 `TIM4`），将 `SysTick` 专留给 FreeRTOS 内核调度节拍。
* **`RCC` & `Clock Configuration`**：
  * 配置外部晶振 `HSE`（如 8 MHz → 72 MHz）。
  * 若开启 `ADC`，注意时钟上限（例如 STM32F103 的 `ADCCLK <= 14 MHz`，72 MHz 主频需将 ADC 分频设为 **`/6` = `12 MHz`**）。

### 2. FreeRTOS 与中断优先级（NVIC）
* **`FREERTOS -> Interface`**：选择 `CMSIS_V2`（生成工程骨架，业务与底层均优先学习/使用原生 FreeRTOS API：`xTaskCreate`、`xQueue...`、`xSemaphore...`、`xStreamBuffer...`、`xTimer...`、`xEventGroup...`）。
* **`Memory management scheme`**：默认选 **`heap_4`**（支持内存碎片合并）；`TOTAL_HEAP_SIZE` 按 MCU 总 RAM 合理预留（如 F103C8T6 20 KB RAM 设 `10240` Bytes；注意 `ucHeap` 会静态算入编译器统计的 RAM 占用中）。
* **`Config parameters` 推荐开启**：
  * `USE_MUTEXES = Enabled`
  * `USE_RECURSIVE_MUTEXES = Enabled`
  * `USE_COUNTING_SEMAPHORES = Enabled`
  * `USE_TIMERS = Enabled`
  * `USE_TRACE_FACILITY = Enabled`
  * `USE_STATS_FORMATTING_FUNCTIONS = Enabled`（支持 `vTaskList()` 打印任务表与栈水位）
* **`NVIC` 优先级铁律**：
  * `Priority Group`：`4 bits for pre-emption priority, 0 bits for subpriority`。
  * **凡是会在中断里调用 FreeRTOS `FromISR` API 的外设中断（`EXTI`、`USART`、`DMA`、`TIM` 等），抢占优先级必须设为 `>= configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY`（CubeMX 默认阈值为 `5`，建议设 `5 ～ 15`）**，否则运行期触发 `configASSERT` 卡死。

### 3. 常见学习/实战外设参考配置
* **GPIO 输出 / LED**：推挽输出（可标注 `User Label`）。
* **按键外部中断（EXTI）**：按电路选择上拉下降沿（按下接地）或下拉上升沿，**切记在 `NVIC` 中勾选开启对应的 `EXTI lineX interrupt`**。
* **串口（USART + DMA）**：异步模式 + 添加 **`USARTx_RX` DMA（`Normal` 模式）** + 勾选 **`USARTx global interrupt`**（配合 `HAL_UARTEx_ReceiveToIdle_DMA` 实现不定长接收）。
* **PWM**：通用定时器选 `PWM Generation CHx`（如 72 MHz 主频设 `PSC=71, ARR=999` 即为 `1 kHz`、占空比 `0~1000`；避开已被 `SYS` 占用的 `TIM4`）。
* **I2C / SPI**：SPI 建议用 `Hardware NSS = Disable` + 单独配普通 `GPIO_Output` 作为软件片选 `CS`（方便一总线挂多从机）。

### 4. Project Manager（固定不变）
* **`Project`**：纯英文无空格路径，**`Toolchain / IDE` 选择 `CMake`**。
* **`Code Generator`**：
  * 勾选 `Copy only the necessary library files`
  * 勾选 `Generate peripheral initialization as a pair of '.c/.h' files per peripheral`
  * 勾选 `Keep User Code when re-generating`
  * 勾选 `Delete previously generated files when not re-generated`

---

## 二、构建系统与 VS Code 接入规范（CMake + clangd + OpenOCD）

### 1. 目录边界与 CubeMX 保护区
* **`cmake/stm32cubemx/CMakeLists.txt`**：由 CubeMX 全权覆盖管理，**绝对不要手动修改**。
* **根目录 `CMakeLists.txt`**：CubeMX 只生成一次，永远不被覆盖。统一在用户代码区加入 `User/` 自动扫描与三层头文件路径：

```cmake
# Add user sources
file(GLOB_RECURSE USER_SOURCES "User/*.c")
target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    ${USER_SOURCES}
)

# Add include paths
target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
    User/Bsp/Inc
    User/Mode/Inc
    User/App/Inc
)
```

* **`Core/Src/freertos.c` 挂载点**：只在 `USER CODE` 保护区写两行对接代码，不把业务逻辑写进 `Core/`：
  ```c
  /* USER CODE BEGIN Includes */
  #include "app_main.h"
  /* USER CODE END Includes */

  /* USER CODE BEGIN RTOS_THREADS */
  App_Main_Init();
  /* USER CODE END RTOS_THREADS */
  ```

### 2. VS Code 与 clangd 配置文件（标准模板）

1. **`.clangd`**（解决交叉编译系统头文件与 CubeMX 头文件误报）：
   ```yaml
   CompileFlags:
     BuiltinHeaders: QueryDriver
   Diagnostics:
     UnusedIncludes: None
   ```
2. **`.vscode/settings.json`**（按本机 Arm GCC 实际路径配置）：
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
3. **`.vscode/launch.json`**（`F5` DAP-Link + OpenOCD 调试）：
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
4. **`.vscode/tasks.json`**（`Ctrl+Shift+B` 一键「只编译」或「编译并烧录」）：
   * **注意 1**：不使用 `"$gcc"`（避免未安装微软 `cpptools` 时出现 JSON 校验警告），统一写 `"problemMatcher": []`。
   * **注意 2**：OpenOCD 命令行中的 `program build/Debug/<工程名>.elf` **必须与根目录 `CMakeLists.txt` 的 `CMAKE_PROJECT_NAME` 完全一致**。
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
           "-f", "interface/cmsis-dap.cfg",
           "-c", "transport select swd",
           "-f", "target/stm32f1x.cfg",
           "-c", "program build/Debug/<CMAKE_PROJECT_NAME>.elf verify reset exit"
         ],
         "options": { "cwd": "${workspaceFolder}" },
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

---

## 三、三层代码架构与严格层级边界

```text
User/
├── Bsp/                     # [第1层] 板级支持层：只对接 HAL 句柄与物理引脚，不含 FreeRTOS 头文件
│   ├── Inc/  bsp_*.h
│   └── Src/  bsp_*.c
├── Mode/                    # [第2层] 模块服务层：对接 BSP，封装 RTOS 互斥锁、缓冲、状态机、定时器、看门狗
│   ├── Inc/  mode_*.h
│   └── Src/  mode_*.c
└── App/                     # [第3层] 应用业务层：只编排场景任务与全局状态仲裁，严禁直接 #include "bsp_*.h"
    ├── Inc/  app_main.h
    └── Src/  app_main.c, app_*.c
```

### 层级调用红线（不可违背）
1. **`App` 层绝对禁止 `#include "bsp_*.h"` 或直接调用 `HAL_xxx`**；一切硬件读写、加锁采样、总线扫描均通过 `Mode` 层暴露的接口完成。
2. **`BSP` 层绝对禁止包含 FreeRTOS 头文件**（不直接写信号量/队列/任务延时），所有异步中断通知一律通过**带 `void *ctx` 参数的函数指针回调**抛给上层（Mode 层）。
3. **单一状态所有权**：同一个物理输出或系统状态（如灯效、电机使能、告警状态）只能由**唯一一个控制/仲裁任务**写入；其余任务只能向该仲裁任务投递请求消息，避免多任务并发修改导致状态打架。

---

## 四、各层编码书写规范（核心约束）

### 1. BSP 层规范（静态多实例表 + `void *ctx` + EXTI 统一收口）
* **0 动态内存分配**：全部采用 **`逻辑枚举 Bsp_xxxId_t` + `static const` 硬件映射表 + 枚举边界校验**，天然支持同一外设扩展多路实例（多串口、多 PWM、多 ADC、多 SPI 从机），且不占用额外堆内存。
* **`bsp_gpio` 作为全工程普通 IO 与 EXTI 的唯一底层**：
  * 全局引脚表包含 `{ port, pin, active_level }`，提供 `SetActive` / `IsActive` / `Write` / `Read` / `Toggle`。
  * **全工程只允许在 `bsp_gpio.c` 中实现一次 `HAL_GPIO_EXTI_Callback()`**，内部遍历引脚表将中断分发到 `Bsp_Gpio_RegisterExtiCallback(id, cb, ctx)` 注册的回调，彻底避免多外设重定义冲突。
  * `bsp_led`、`bsp_key`、`bsp_spi` 的软件片选 `CS` 全部委托给 `bsp_gpio`。
* **异步中断回调统一携带 `void *ctx`**：方便 Mode 层的同一个处理函数同时服务多路同类外设。
* **各外设必避坑点**：
  * **`bsp_uart`**：`HAL_UARTEx_ReceiveToIdle_DMA()` 后必须立刻调用 `__HAL_DMA_DISABLE_IT(huart->hdmarx, DMA_IT_HT)` 关闭半满中断，并在 `HAL_UARTEx_RxEventCallback()` 与 `HAL_UART_ErrorCallback()` 中重新挂起接收；实现 `__io_putchar()` 自动将 `\n` 补 `\r` 对接 `syscalls.c`。
  * **`bsp_adc`**：F1 等系列上电在开中断阶段调用 `HAL_ADCEx_Calibration_Start()` 完成校准；提供 `ReadMillivolts()` 整型毫伏换算（避免强制开浮点 `printf` 膨胀 Flash）。
  * **`bsp_i2c`**：对外统一传 **7 位设备地址**，内部自动 `dev_addr_7bit << 1`。
  * **`bsp_spi`**：区分 **Bus（物理 SPI 控制器）** 与 **Dev（片选从机）** 两张表，`TransmitReceive(dev, ...)` 内部自动根据 `dev` 选择总线与片选脚。

### 2. Mode 层规范（并发安全 + 缓冲 + 定时 + 软件看门狗）
* **共享外设必加 `Mutex`**：
  * `mode_log`：用互斥锁保护 `vprintf` 与静态全局缓冲区 `s_task_list_buf[512]`（注意不要把 512B 大数组放在任务局部变量栈上）。
  * `mode_adc_monitor`：用 `s_adc_mutex` 保护所有 ADC 采样接口（周期滤波与控制台即时读取共用同一 `ADC` 外设时不发生竞态）。
  * `mode_bus`：**按物理总线编号分配独立 `Mutex`**（不同 I2C/SPI 总线互不阻塞，同总线下多个从机共享同一把锁）。
* **中断到任务的数据通道**：
  * 按键类（`mode_key`）：`EXTI ISR` 调 `xSemaphoreGiveFromISR` + `portYIELD_FROM_ISR` → 独立小任务消抖 20ms 并检测短/长按 → 写入事件队列。
  * 串口不定长收发（`mode_uart_cmd`）：先创建 `xStreamBufferCreate()` 再开启 DMA；`IDLE ISR` 调 `xStreamBufferSendFromISR` → 任务调 `ReadLine` 阻塞取行。
* **轻量周期逻辑复用软件定时器（Software Timer）**：
  * 灯效（`mode_led_pwm`）、软件看门狗（`mode_daemon`）由周期软件定时器驱动，省下任务栈空间；
  * **严禁在软件定时器回调中调用任何可能阻塞的函数**（例如往 App 队列发消息必须用 `timeout = 0`）。
* **自带 `mode_daemon` 软件看门狗**：
  * 静态槽位表（0 `malloc`）+ 100ms 软件定时器倒计时；任务正常周期喂狗，超时自动触发离线回调、恢复喂狗触发上线回调。

### 3. App 层规范（分阶段初始化 + 仲裁 + 资源控制）
* **分阶段关中断安全初始化（`App_Main_Init()`）**：
  1. **阶段 1（开中断）**：先调用依赖 `HAL_GetTick()` 的硬件初始化/校准（如 `Mode_LedPwm_HwInit()`、`Mode_Adc_HwInit()`）。
  2. **阶段 2（`__disable_irq()` 关全局中断）**：创建全部 Mode 对象（信号量/互斥锁/流缓冲区/定时器）、挂接 EXTI 与 DMA 中断、创建 App 队列与事件组、创建 App 任务。
  3. **退出阶段**：不提前手动 `__enable_irq()`，直接返回 `main()`，由 `osKernelStart()` → `prvPortStartFirstTask()` 执行 `cpsie i` 原子恢复全局中断；开机打印横幅放到首个运行的任务内输出。
* **仲裁与解耦**：
  * 通过带标签联合体消息（`App_MonitorMsg_t`）向 `Monitor` 统一投递传感器数据、按键请求、控制台命令与看门狗事件；由 `Monitor` 独占控制 `Mode_LedPwm`，实现告警优先抢占与恢复后自动还原。
* **注释与资源纪律**：
  * 所有 `.h` / `.c` 文件头、关键结构体、函数及难点逻辑必须配**清晰易懂的中文注释**（说明“为什么这样写”，不仅是“做了什么”）。
  * 避免使用 `sscanf` 等高 Flash/高栈开销函数；调用 `printf` / `Mode_Log_Printf` 的任务栈不低于 `224` words；严格控制在 `-Wall` 下 **0 警告 0 报错**。

---

## 五、下一次直接发给 AI 的提示词模板（复制即用）

下次在 CubeMX 配好新工程后，把下面的提示词模板连同你的工程路径和 CubeMX 外设说明一起发给 AI 即可：

```text
请参照仓库文档中的《STM32CubeMX + FreeRTOS 三层架构工程搭建规范》（遵循 HAL -> BSP -> Mode -> App 架构）为我的新工程搭建底层驱动、中间模块、应用业务与 VS Code 构建调试配置：

1. 【工程路径与芯片】
   - 工程根目录：<例如 E:\ST\my_project>
   - 目标芯片与 SVD：<例如 STM32F103C8T6，SVD 路径 D:/Tools/svd/STM32F103xx.svd>
   - 下载器：<DAP-Link (OpenOCD)>

2. 【我在 CubeMX 配置的外设与引脚】
   - <列出你配好的引脚/外设/DMA/中断，或直接让你读取根目录下的 .ioc 和 Core/Src/*.c>

3. 【我想实现的 App 业务场景】
   - <描述你要做的具体功能，例如：按键控制、传感器采集、串口命令行、报警联动、离线看门狗等>

4. 【硬性编码与构建规范】
   - 构建风格保持与本仓库一致：根目录 CMakeLists.txt 使用 GLOB_RECURSE 扫描 User/*.c 并包含 User/{Bsp,Mode,App}/Inc；不要修改 cmake/stm32cubemx/CMakeLists.txt；只用 CubeMX 的 Core/Src/freertos.c USER CODE 保护区挂载 App_Main_Init()。
   - 配齐 .clangd（含 BuiltinHeaders: QueryDriver 与 UnusedIncludes: None）、.vscode/settings.json、launch.json、tasks.json（注意 tasks.json 使用 "problemMatcher": [] 且 .elf 名称匹配 CMakeLists.txt）。
   - User/Bsp/：禁止包含 FreeRTOS 头文件；全部采用静态枚举+映射表+void*ctx 回调，0 malloc；bsp_gpio 统一管理普通 IO 与唯一的 HAL_GPIO_EXTI_Callback 分发；串口关闭 DMA_IT_HT。
   - User/Mode/：对共用外设/总线加 Mutex；中断数据走 FromISR 信号量或 StreamBuffer；提供 mode_daemon 软件看门狗与 mode_log（静态缓冲区防栈溢出）。
   - User/App/：严禁 #include "bsp_*.h"；共享硬件状态由唯一仲裁任务独占；App_Main_Init() 分两阶段初始化（先开中断做需 HAL_GetTick 的校准，再 __disable_irq() 创建全部 RTOS 对象和任务，由 osKernelStart 自动开中断）。
   - 所有代码必须附带详细的中文注释（写清楚原因和机制），并在完成后实测 cmake 编译（0 警告 0 报错）、扫描确认 User/App 无 bsp_ 直接引用、以及用 clangd --check 验证无真实报错。
```

---

## 六、交付前自动化验证清单

每次 AI 或人工按本规范写完代码后，必须按顺序执行以下 4 项检查：

1. **构建验证**：运行 `cmake --preset Debug && cmake --build --preset Debug`，确认 **0 警告 0 报错**，并检查 `RAM` 与 `FLASH` 占比在芯片余量范围内。
2. **层级越界扫描**：扫描 `User/App/` 目录中是否出现 `^\s*#include\s+[<"]bsp_`，必须为 **0 次**。
3. **`clangd` 静态检查**：对 `User/` 下所有 `.c` 文件执行 `clangd --compile-commands-dir=... --query-driver=... --check=...`，确认无真实语法或头文件报错。
4. **烧录配置核对**：检查 `.vscode/tasks.json` 中的 `program build/Debug/<工程名>.elf` 与 `CMakeLists.txt` 的 `CMAKE_PROJECT_NAME` 完全一致，`launch.json` 中的 `target/stm32xxx.cfg` 与芯片系列匹配。

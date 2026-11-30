# Windows内存取证 memory forensics

使用dumpit对windows memory做镜像，使用volatility取证分析镜像

## 内存取证
计算机操作系统和应用程序在运行过程中，会使用**主内存（RAM）**来执行各种任务。

物理内存属于一种易失性数据（Volatile Data），其中可能包含大量有价值的信息，例如：
- 正在运行的应用程序
- 正在运行的进程
- 网络连接
- 内核模块
- 打开的文件
- 用户及系统相关信息
- 其他运行时数据
这些信息通常会在计算机重新启动或断电后丢失。

因此，**内存取证（Memory Forensics）**通常是指：<br>
对计算机及相关智能设备运行过程中存储在物理内存中的临时数据进行采集和分析，从中提取具有取证价值的信息。

与磁盘取证相比，内存取证最大的特点是能够分析系统运行时的状态。

## Dumpit
DumpIt用于将Windows系统的物理内存保存为内存镜像文件（Memory Image），以便后续进行取证分析。其主要用途是：将当前Windows系统的RAM内容完整保存下来，所以Dumpit需要安装在需要取证的系统里。生成的内存镜像可以之后导入Volatility等内存取证工具进行分析。

![Dumpit](../../images/lab7/Dumpit.png)

## Volatility
导入linux后打开volatility，常见操作命令：
| Command | Function |
| :--- | :--- |
| `volatility -f Win7.raw imageinfo` | 获取内存镜像的基本信息，识别 Windows 系统版本及推荐的 Profile |
| `volatility -f Win7.raw --profile=Win7SP1x64 pslist` | 查看内存镜像中正在运行的进程 |
| `volatility -f Win7.raw --profile=Win7SP1x64 hivelist` | 查看 Windows 注册表 Hive 的虚拟内存地址 |
| `volatility -f Win7.raw --profile=Win7SP1x64 hivedump -o 0xfffff8a0005cb010` | infinite output 根据指定的 Hive 地址，导出该注册表 Hive 中的键和值 |
| `volatility -f Win7.raw --profile=Win7SP1x64 printkey -K "SAM\Domains\Account\Users\Names"` | 查看 Windows 用户账户信息 |
| `volatility -f Win7.raw --profile=Win7SP1x64 printkey -K "SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon"` | 查看 Windows 最后登录用户等登录相关信息 |
| `volatility -f Win7.raw --profile=Win7SP1x64 userassist` | 查看用户运行过的程序、运行次数及最后运行时间 |
| `volatility netscan -f Win7.raw --profile=Win7SP1x64` | 查看内存镜像中的网络连接信息 |

## 内存取证发现恶意软件Cridex
`volatility -f cridex.vmem imageinfo`观察信息，发现profile是WinXPSP2x86。
![imageinfo](../../images/lab7/imageinfo.png)

`volatility -f cridex.vmem --profile=WinXPSP2x86 pstree`查看进程数

`volatility connscan -f cridex.vmem --profile=WinXPSP2x86`查看网络连接

`volatility -f cridex.vmem --profile=WinXPSP2x86 getsids -p 1484`查看指定进程（网络连接发现的）的sid

`volatility -f cridex.vmem --profile=WinXPSP3x86 dlllist -p 1484`查看指定进程加载的dll数量

`volatility -f cridex.vmem --profile=WinXPSP3x86 malfind -p 1484 -D ./`功能malfind查看可疑内存地址
![malfind](../../images/lab7/malfind.png)

`volatility -f cridex.vmem --profile=WinXPSP3x86 cmdline`查看进程启动命令行参数

`volatility -f cridex.vmem --profile=WinXPSP3x86 procdump -p 1640 --dump-dir .`提取进程可执行文件，便于后续恶意软件分析
![procdump](../../images/lab7/procdump.png)
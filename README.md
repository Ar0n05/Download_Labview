# LabVIEW 2019 安装说明

本目录包含 LabVIEW 2019、视觉模块、myRIO 工具包及相关配置说明。建议按照文件夹名称中的步骤顺序完成安装。

> 本仓库仅提供安装与配置说明，不提供 NI 软件安装镜像或第三方激活工具。请从 [NI 官方网站](https://www.ni.com/zh-cn/support/downloads/software-products.html) 下载软件，并使用有效许可证激活。

## 安装前准备

- 操作系统：Windows
- 建议使用管理员账户执行安装
- 确保磁盘有足够的可用空间
- 如电脑中已有其他版本的 NI 软件，请先确认版本兼容性

## 安装步骤

### 1. 安装 LabVIEW 2019 本体

进入 `本体_step1` 文件夹。

1. 挂载 `ni-labview-2019-x86-zh-cn_19.1.0_offline.iso`。
2. 运行镜像中的安装程序，并按照提示完成 LabVIEW 2019 SP1 中文版安装。
3. 根据项目需要，安装以下视觉组件：
   - `ni-vision-acquisition_19.0.0.49152-0+f0_offline.iso`：视觉采集软件
   - `ni-vision-development-module_19.0.0_offline.iso`：视觉开发模块
4. 安装程序提示重启时，请先保存工作并重新启动电脑。

### 2. 安装 myRIO 工具包

进入 `myrio2019_step2` 文件夹。

1. 挂载 `3.ni-labview-2019-myrio-toolkit-x86_7.0.0_offline.iso`。
2. 运行安装程序。
3. 安装时选择对 LabVIEW 2019 的支持。
4. 完成安装后重新启动电脑。

组件用途及其他可选模块见 [myrio2019_step2/说明.txt](myrio2019_step2/说明.txt)。

### 3. 激活许可证

请使用有效的 NI 账户、序列号或组织提供的许可证，通过 NI License Manager 激活所安装的产品。

详细说明见 [NI Licences_step3/read me.txt](NI%20Licences_step3/read%20me.txt)。

### 4. 安装驱动并配置 myRIO

进入 `安装软件_step4` 文件夹，按照 [read me.txt](安装软件_step4/read%20me.txt) 检查 NI-RIO、LabVIEW Real-Time Module 和 myRIO 设备中的软件版本。

## 安装后检查

1. 打开 LabVIEW 2019，确认程序能够正常启动。
2. 打开 NI License Manager，确认所需产品已正确授权。
3. 打开 NI MAX，确认 myRIO 能够被识别。
4. 检查电脑端和 myRIO 端的软件版本是否兼容。

## 常见问题

- **安装程序无法启动**：右键安装程序，选择“以管理员身份运行”。
- **NI MAX 找不到 myRIO**：检查 USB 或网络连接，并确认已安装 NI-RIO 驱动。
- **项目无法打开或部署**：检查 LabVIEW、Real-Time Module、myRIO Toolkit 和设备端软件的版本是否匹配。
- **安装后组件未显示**：重新启动电脑，再打开 NI Package Manager 检查“已安装”列表。

> 注意：不同 NI 产品之间存在版本兼容要求。不要随意卸载已有驱动或模块；操作前建议记录当前版本，并备份重要项目。

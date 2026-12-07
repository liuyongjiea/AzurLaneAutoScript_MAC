## macOS 使用说明（本 Fork 新增）

本 Fork 在原版基础上补充了 macOS（Apple Silicon 经 Rosetta 2 + x86_64 版 CPython 3.8）的运行支持。
启动后会以本机 web 浏览器打开，若未自动打开，可点击输出日志的 url 链接；若打开为空白页，将 0.0.0.0改为localhost或 127.0.0.1

### 相对原版的改动

- 新增 `requirements-macos.txt`：基于 `requirements.txt` 针对 macOS 平台调整的依赖清单，主要修改如下：
  - `numpy` 1.16.6 → 1.19.5（1.16.6 没有 macOS x86_64 的 cp38 wheel，且 `cnocr==1.2.2` 限制 numpy < 1.20）；
  - `av` 10.0.0 → 12.3.0（PyAV 10.0.0 没有 macOS wheel）；
  - 移除 Windows 专属依赖 `pywin32==301`；
  - `uvicorn[standard]` 改为 `uvicorn` 并显式固定 extras，避免拉入 `uvloop`；
  - `requests` 2.18.4 → 2.20.0（`mxnet==1.6.0` 要求 requests >= 2.20）。

### 安装步骤

1. Apple Silicon 机器先安装 Rosetta 2：

   ```bash
   softwareupdate --install-rosetta
   ```

2. 安装 uv 并准备 CPython 3.8（3.8 在 macOS 只有 x86_64 构建，uv 会自动选择）：

   ```bash
   uv python install 3.8
   ```

3. 创建虚拟环境并安装依赖：

   ```bash
   uv venv --python 3.8 .venv
   uv pip install -r requirements-macos.txt
   ```

   如需显式指定 x86_64 解释器路径，可改为：

   ```bash
   uv venv --python .uv-python/cpython-3.8.11-macos-x86_64-none/bin/python3.8 .venv
   uv pip install -r requirements-macos.txt
   ```

4. 启动图形界面：

   ```bash
   python gui.py
   ```
其余安装、模拟器连接、远程控制等内容，请参考原版[安装教程](https://github.com/LmeSzinc/AzurLaneAutoScript/wiki/Installation_cn)。

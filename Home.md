# CLIProxyAPI 数据持久化与一键启动脚本使用说明（适合小白，小白用ai撰写，适合部署在本地）

## 一、这个脚本是干什么的？

这个 PowerShell 脚本是给 **CLIProxyAPI（一个本地转发的 AI API 程序）** 用的“管家脚本”，主要做几件事：

1. **一键启动 CLIProxyAPI**
   自动找到同目录下的 `cli-proxy-api.exe` 和 `config.yaml`，帮你启动程序。

2. **自动导入历史用量数据（Import）**
   如果你以前导出了使用记录（`usage_data.json`），脚本启动时会自动帮你导入，避免丢失额度或统计数据。

3. **周期性导出用量数据（Export）**
   程序运行期间，脚本会每隔一段时间（比如 60 秒）自动请求管理接口，把当前使用数据保存到本地 `data\usage_data.json`。
   这样你：
   - 迁移电脑时，直接带上这个文件就行；
   - 程序挂了或系统崩了，也能恢复大部分数据。

4. **自动清理旧日志（Log Cleanup）**
   定期删除 `logs` 目录里“很久以前”的日志文件，避免日志越积越多，占满硬盘。

5. **退出时自动关闭 CLIProxyAPI 进程**
   你手动关闭脚本窗口时，它会尝试正常关闭 CLIProxyAPI 进程，不会留下一堆僵尸进程。

---

## 二、适合什么人、什么场景？

- 你是 **完全不懂命令行的小白**，只想“**双击一个文件就能启动**”；
- 会在多台电脑之间 **迁移 CLIProxyAPI 配置 / 用量**；
- 害怕忘记备份、又想让 **用量数据自动保存**；
- 想让程序长期运行，但又不想 **日志无限膨胀** 占硬盘。

---

## 三、环境与准备工作

**系统：**
- Windows 10 / 11（默认自带 PowerShell，无需额外安装）

**你需要准备的文件（都放在同一目录）：**

```text
CLIProxyAPI/
├─ cli-proxy-api.exe       ← 官方提供的程序
├─ config.yaml             ← 官方配置文件（你自己按说明配置）
├─ start.ps1               ← 本文提供的一键启动脚本
├─ start.bat               ← 方便双击运行的小批处理
├─ data/                   ← 运行时自动创建，用来放 usage_data.json
└─ logs/                   ← 程序/脚本自动写日志的目录（可自动清理）
```

---

## 四、需要你自己配置的几个地方（很重要）

在下面的完整代码中，有 **4 个地方需要根据你自己的情况确认 / 修改**，都已经用注释标出来了：

1. **API 地址 `$ApiBaseUrl`**

```powershell
$ApiBaseUrl = "http://127.0.0.1:8317"
```

- 如果你 **没有改过 CLIProxyAPI 的监听地址和端口**，就保持默认不动。
- 如果你在 `config.yaml` 里把端口改成了 9000、或者绑定到其他 IP，比如：
  - `http://0.0.0.0:9000`
  - `http://192.168.1.10:8000`

  那这里就要改成 **完全一致**，例如：

  ```powershell
  $ApiBaseUrl = "http://127.0.0.1:9000"
  ```

2. **管理密钥 `$ManagementKey`（示例占位）**

```powershell
$ManagementKey = "YOUR_MANAGEMENT_KEY_HERE"
```

- 这是访问管理接口（导入/导出用量数据）用的密码。
- **必须与你的 `config.yaml` 里配置的管理密码一致**，否则导入、导出都会失败。
- 例如你在 `config.yaml` 里写的是：

  ```yaml
  management:
    enable: true
    key: "my-super-secret-key-123"
  ```

  那脚本中就要改为：

  ```powershell
  $ManagementKey = "my-super-secret-key-123"
  ```

> 注意：上面这个 `"my-super-secret-key-123"` 只是范例，你实际用什么，只要和 `config.yaml` 中一致即可。

3. **日志保留天数 `$LogExpireDays`**

```powershell
$LogExpireDays = 7
```

- 比如你希望 **只保留最近 7 天的日志**，就写 7；
- 如果希望保留最近 30 天，就写：

  ```powershell
  $LogExpireDays = 30
  ```

4. **导出间隔 `$ExportIntervalSeconds`**

```powershell
$ExportIntervalSeconds = 60   # 每 60 秒导出一次
```

- 建议范围：`30 ~ 300` 秒（30 秒到 5 分钟）
- 导出太频繁会多一些 API 请求（但一般问题不大），太久才导出一次，万一系统崩溃可能会丢最近一段的用量数据。

---

## 五、如何使用（一步一步）

1. **准备目录**
   新建一个文件夹，比如 `D:\CLIProxyAPI`，把以下文件放进去：
   - `cli-proxy-api.exe`
   - `config.yaml`
   - 新建文件，把本文给出的 `start.ps1` 保存到这里
   - 新建文件，把本文给出的 `start.bat` 也保存到这里

2. **修改配置（只改 4 个地方）**
   用记事本或 VS Code 打开 `start.ps1`，根据上面【四】中的说明，检查/修改：
   - `$ApiBaseUrl`
   - `$ManagementKey`
   - `$LogExpireDays`
   - `$ExportIntervalSeconds`

3. **首次运行**
   - 在资源管理器中双击 `start.bat`
   - 看到黑色窗口（命令行），里面有类似：
     - “Starting CLIProxyAPI…”
     - “Exporting usage data…”
     - “Entering loop: Export every 60 seconds…”
   就说明成功了。

<img width="1707" height="862" alt="image" src="https://github.com/user-attachments/assets/ba323017-192b-402c-a7a7-64ff8bae2821" />


4. **正常退出**
   - 要停止时，在黑色窗口按 `Ctrl + C`，然后按 `Y`/`回车` 确认。
   - 脚本会尝试把 CLIProxyAPI 一起关闭。

5. **迁移到新电脑 / 新目录**
   - 复制整个文件夹（包含 `data\usage_data.json`、`config.yaml` 等）到新位置；
   - 在新电脑上双击 `start.bat`，
   - 脚本会先启动程序，然后自动把旧的 `usage_data.json` 导入进去。

---

## 六、常见问题

1. **窗口一闪而过 / 很快关掉**
   - 用右键菜单选择“以管理员身份运行 PowerShell”，然后：
     ```powershell
     cd D:\CLIProxyAPI  # 换成你的实际目录
     .\start.ps1
     ```
   - 看看报错提示，一般是：
     - 找不到 `cli-proxy-api.exe`
     - 找不到 `config.yaml`
     - 管理密码不对

2. **提示执行策略不允许运行脚本**
   - 在 PowerShell 中运行：
     ```powershell
     Set-ExecutionPolicy Bypass -Scope Process -Force
     .\start.ps1
     ```

3. **导出/导入失败**
   - 大多是 `$ManagementKey` 或 `$ApiBaseUrl` 不正确；
   - 或 CLIProxyAPI 配置中未启用管理接口（`management.enable: true`）。

4.语法报错（应该是这样定义）
把代码放到krio、CC、codex等里面来进行编辑。我直接使用ai给出的代码会报错。

---

## 七、完整脚本代码（start.ps1）

下面是去掉你个人信息后、带详细注释的完整脚本，可以直接复制使用：

```powershell
# ============================================================
# CLIProxyAPI Startup Script with Import/Export and Log Cleanup
#
# 功能：
#   1. 启动 cli-proxy-api.exe
#   2. 启动后自动导入历史 usage_data.json
#   3. 运行期间定时导出 usage_data.json
#   4. 自动清理旧日志文件
#
# 使用前提：
#   - 本脚本与 cli-proxy-api.exe、config.yaml 在同一目录
#   - 已在 config.yaml 中正确配置管理接口和管理密钥
# ============================================================

Set-StrictMode -Version Latest
$ErrorActionPreference = "Stop"

# ===== 1. 基本路径配置（一般不用改，只要文件都放在同一目录，那么就会自动识别路径） =====
$BaseDir    = Split-Path -Parent $MyInvocation.MyCommand.Definition
$ExePath    = Join-Path $BaseDir "cli-proxy-api.exe"   # 程序文件
$ConfigPath = Join-Path $BaseDir "config.yaml"         # 配置文件
$DataDir    = Join-Path $BaseDir "data"                # 存 usage_data.json 的目录
$UsageFile  = Join-Path $DataDir "usage_data.json"     # 导入/导出的用量数据文件
$LogsDir    = Join-Path $BaseDir "logs"                # CLIProxyAPI 写日志的目录

# ★★ 需要与你的 CLIProxyAPI 实际监听地址一致 ★★
#   - 默认是 http://127.0.0.1:8317
#   - 如果你在 config.yaml 里改过端口或 IP，这里也要同步修改
$ApiBaseUrl = "http://127.0.0.1:8317"

# ===== 2. 管理密钥 & 频率等（这里是你主要要看的几个参数） =====

# ★★ 管理密钥：必须与 config.yaml 中的 management.key 一致 ★★
# 例如 config.yaml 里：
#   management:
#     enable: true
#     key: "my-super-secret-key-123"
# 那这里就要写成同样的字符串：
#   $ManagementKey = "my-super-secret-key-123"
$ManagementKey = "YOUR_MANAGEMENT_KEY_HERE"

# 日志保留天数：超过多少天的日志会被自动删除
#   例如：7 = 只保留最近 7 天的日志
$LogExpireDays = 7

# 导出频率（秒）：每隔多少秒导出一次 usage_data.json
#   建议：60 秒以上（1 分钟或更久）
$ExportIntervalSeconds = 60   # 每 60 秒导出一次

# ===== 3. 导出使用数据 =====
function Export-Usage {
    if (-not (Test-Path $DataDir)) {
        New-Item -ItemType Directory -Path $DataDir | Out-Null
    }
    $url = "$ApiBaseUrl/v0/management/usage/export"
    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    Write-Host "[$timestamp] Exporting usage data to $UsageFile"

    try {
        # 向管理接口发送请求，导出用量数据到本地 JSON 文件
        curl.exe -s -H "Authorization: Bearer $ManagementKey" $url -o $UsageFile
        Write-Host "[$timestamp] Export successful" -ForegroundColor Green
    } catch {
        Write-Host "[$timestamp] Export failed: $_" -ForegroundColor Red
    }
}

# ===== 4. 导入使用数据 =====
function Import-Usage {
    if (-not (Test-Path $UsageFile)) {
        Write-Host "Usage file not found: $UsageFile, skipping import" -ForegroundColor Yellow
        return
    }

    $url = "$ApiBaseUrl/v0/management/usage/import"
    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    Write-Host "[$timestamp] Importing usage data from $UsageFile"

    try {
        # 把本地 JSON 文件内容 POST 到管理接口，恢复用量数据
        $result = curl.exe -s -X POST `
            -H "Authorization: Bearer $ManagementKey" `
            -H "Content-Type: application/json" `
            -d "@$UsageFile" $url

        Write-Host "[$timestamp] Import successful: $result" -ForegroundColor Green
    } catch {
        Write-Host "[$timestamp] Import failed: $_" -ForegroundColor Red
    }
}

# ===== 5. 清理旧日志 =====
function Cleanup-Logs {
    if (-not (Test-Path $LogsDir)) {
        Write-Host "Log directory does not exist: $LogsDir, skipping cleanup" -ForegroundColor Yellow
        return
    }

    $cutoff = (Get-Date).AddDays(-$LogExpireDays)
    # 找出 logs 目录中，最后修改时间早于 cutoff 的所有文件
    $files = Get-ChildItem -Path $LogsDir -File -Recurse |
             Where-Object { $_.LastWriteTime -lt $cutoff }

    $count = 0
    foreach ($f in $files) {
        try {
            Remove-Item $f.FullName -Force
            $count++
        } catch {
            Write-Host "Delete failed: $($f.FullName)" -ForegroundColor Red
        }
    }

    Write-Host "Log cleanup complete, deleted $count files older than $LogExpireDays days" -ForegroundColor Green
}

# ===== 6. 等待端口就绪（确认 CLIProxyAPI 已经启动） =====
function Wait-ForPort {
    param([int]$TimeoutSec = 30)

    Write-Host "Waiting for CLIProxyAPI to start (max $TimeoutSec seconds)..."
    $elapsed = 0

    while ($elapsed -lt $TimeoutSec) {
        try {
            $tcp = New-Object System.Net.Sockets.TcpClient
            $tcp.Connect("127.0.0.1", 8317)  # 这里默认是 8317，如果你改了端口，可以同步修改
            $tcp.Close()
            Write-Host "CLIProxyAPI port is ready" -ForegroundColor Green
            return $true
        } catch {
            Start-Sleep -Seconds 1
            $elapsed++
        }
    }

    Write-Host "Timeout waiting for port" -ForegroundColor Red
    return $false
}

# ===== 7. 启动 CLIProxyAPI 进程 =====
function Start-CliProxy {
    if (-not (Test-Path $ExePath))   { throw "Program not found: $ExePath" }
    if (-not (Test-Path $ConfigPath)){ throw "Config not found: $ConfigPath" }

    Write-Host "Starting CLIProxyAPI..."
    $p = Start-Process -FilePath $ExePath -ArgumentList "--config", $ConfigPath -PassThru
    return $p
}

# ===== 8. 主流程入口 =====
Write-Host "======================================" -ForegroundColor Cyan
Write-Host "  CLIProxyAPI Startup Script" -ForegroundColor Cyan
Write-Host "  Directory: $BaseDir" -ForegroundColor Cyan
Write-Host "  Export Interval: Every $ExportIntervalSeconds seconds" -ForegroundColor Cyan
Write-Host "======================================" -ForegroundColor Cyan

# 如果 data 目录不存在，先创建
if (-not (Test-Path $DataDir)) {
    New-Item -ItemType Directory -Path $DataDir | Out-Null
    Write-Host "Created data directory: $DataDir"
}

# 1. 启动主程序
$proc = Start-CliProxy

# 2. 等待端口就绪
$ready = Wait-ForPort -TimeoutSec 30
if (-not $ready) {
    Write-Host "Program may have startup issues, but continuing..." -ForegroundColor Yellow
}

# 3. 导入历史用量数据
Import-Usage

# 4. 清理旧日志
Cleanup-Logs

# 5. 进入定时导出循环
Write-Host ""
Write-Host "Entering loop: Export every $ExportIntervalSeconds seconds, press Ctrl+C to exit" -ForegroundColor Cyan

try {
    while ($true) {
        Start-Sleep -Seconds $ExportIntervalSeconds
        Export-Usage
    }
} finally {
    Write-Host ""
    Write-Host "Exiting, attempting to stop CLIProxyAPI process..." -ForegroundColor Yellow

    if ($proc -and -not $proc.HasExited) {
        try { $proc.CloseMainWindow() | Out-Null } catch {}
        Start-Sleep -Seconds 2
        try { $proc.Kill() | Out-Null } catch {}
    }

    Write-Host "Exited" -ForegroundColor Green
}
```

---

## 八、配套批处理（start.bat，方便双击，用于直接运行上述脚本）

放在同一目录，用于双击启动上面的脚本：

```bat
@echo off
setlocal
cd /d "%~dp0"

:: 绕过执行策略，调用同目录的 start.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File "%~dp0start.ps1"

:: 运行完后保留窗口，方便查看报错
pause
endlocal
```
## 关于云端部署的数据持久化，我也发现一篇文章，仅供zeabur部署的小伙伴们参考。
https://linux.do/t/topic/1375275

## 后续改进——将数据持久化与更新集中在一个界面内
后续再次更新了一下，感觉脚本太多，于是决定集中在一个界面内


<img width="1919" height="1022" alt="image" src="https://github.com/user-attachments/assets/561b6bb4-0398-41d8-99bd-ad4dfc40a7c2" />

<img width="1915" height="1004" alt="image" src="https://github.com/user-attachments/assets/91063b97-f59d-4f9c-8597-17c8fba976de" />


<img width="1918" height="992" alt="image" src="https://github.com/user-attachments/assets/b96d6fb7-67f1-4a56-8357-c9d44c0550bb" />

<img width="1902" height="1008" alt="image" src="https://github.com/user-attachments/assets/cc72c054-c8f0-4970-b8b8-cc9cbcadf03c" />

<img width="1919" height="1001" alt="image" src="https://github.com/user-attachments/assets/2bd4c4e4-90f4-4194-af4a-d94bf5a87424" />


<img width="1919" height="952" alt="image" src="https://github.com/user-attachments/assets/3761e911-b778-4436-b25f-d1da15a18f7f" />





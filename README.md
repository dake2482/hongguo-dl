# hongguo-dl · 红果短剧整剧下载 Skill

给一个剧名，完成全流程：**搜索 → 确认第一集 → 下载整部剧 → 校验文件**。

这是一个面向 AI 助手（ZCode / Claude Code 等）的 [Agent Skill](https://code.claude.com/docs/en/skills) 封装：把「具名下载红果短剧」这件事变成一句话的事。底层能力来自 [hongguo-web](https://github.com/dake2482/hongguo-web)（红果短剧网页版服务，App 接口路线，**免登录、1080p**），本仓库只做编排与命令行封装。

```
你：下载《能听懂兽语，我下山后爆火了》
AI：搜索 → 给你第一集链接确认 → 下载 73 集 → 汇报保存位置
```

## 快速开始

### 安装为 Skill

```bash
# ZCode
git clone https://github.com/dake2482/hongguo-dl ~/.zcode/skills/hongguo-dl

# Claude Code
git clone https://github.com/dake2482/hongguo-dl ~/.claude/skills/hongguo-dl
```

装好后对 AI 说「下载短剧《XXX》」即可，AI 会按 [SKILL.md](SKILL.md) 的工作流执行。

## 当前可用版本（2026-12-08 实测）

默认克隆的 hongguo-web 已包含上游 **v1.4.0 分集接口修复**与 **v1.3.5 播放取流修复**，并保留 fork 的 H.265 编码协商：

| 环节 | 当前方式 |
|---|---|
| 搜索 | App 签名接口；不再依赖官网 SSR `searchList` |
| 分集列表 | `POST /novel/player/multi_video_detail/v1`；旧 `multi_video_detail/preload/v1` 已废弃 |
| 播放取流 | `POST reading.snssdk.com/novel/player/video_model/v1/` + `core/thl-sign.js` 便携签名器 |
| 空响应回退 | `video_tab` GET → 旧 `player/v1` POST |
| 特殊编码 | 仅 ByteVC2 时，尽力协商 H.265 档位 |

验证结果：自检 **244/244**，剧名搜索成功，真实单集下载生成可读取的 MP4。

**已有安装不是自动热更新**：需要拉取新代码并重启旧服务，否则 8000 端口上的旧进程会一直生效。

```bash
git -C /path/to/hongguo-web pull --ff-only
python3 /path/to/hongguo-dl/scripts/hongguo.py stop
python3 /path/to/hongguo-dl/scripts/hongguo.py search "剧名"
```

### 直接当命令行用

```bash
python3 scripts/hongguo.py search "能听懂兽语"          # 搜索候选 + 第一集播放地址
python3 scripts/hongguo.py download 7701387039249288217  # 下载整剧（73 集）
python3 scripts/hongguo.py download 7701387039249288217 --start 1 --end 5   # 只下前 5 集
python3 scripts/hongguo.py status dl_xxxxxxxx_1          # 接管进行中的任务
python3 scripts/hongguo.py stop                          # 停止本地服务
```

下载结果：1080p HEVC MP4（`第N集.mp4`）。保存位置由 hongguo-web 检出目录 `server/config/config.json` 的 `runtime.download.dir` 决定（默认其 `download/<剧名>/`，可在该文件里配置本机自定义路径），环境变量 `HONGGUO_DOWNLOAD_DIR` 可临时覆盖。

## 工作流（AI 视角）

1. **search**：按剧名搜索，拿到候选（剧名 / 总集数 / 热度 / series_id / 第一集地址）
2. **确认**：把第一集播放地址给用户打开核对——红果同名与同设定的剧很多，不能跳过
3. **download**：创建批量下载任务，轮询到完成，最后校验 mp4 数量与大小并汇报保存位置

## 依赖

| 依赖 | 用途 | 说明 |
|---|---|---|
| Python 3.8+ | 跑 `scripts/hongguo.py` | 仅标准库，**无需 pip install 任何包** |
| Node.js 18+ | hongguo-web 服务运行时 | **唯一的大件**。hongguo-web 零 npm 依赖（`dependencies: {}`，**不需要 `npm install`**） |
| git | 首次自动克隆 hongguo-web | 之后升级也靠它 |
| 网络 | 接口与下载 | 需直连 `*.fqnovel.com`（App 接口）与 `qznovelvod.com`（视频 CDN）；全程无需账号，服务直连不走系统代理 |
| 磁盘 | 存剧 | 1080p 一部剧约 200–500MB |
| ffmpeg | — | **不需要**（视频解密与封装在 hongguo-web 内为纯 JS 实现） |

首次运行时脚本会自动完成：查找/克隆 hongguo-web → 启动本地服务（127.0.0.1:8000）→ 获取 api_key，之后所有命令复用该服务。

### 与自部署 hongguo-web 实例的关系

skill **不依赖**任何预先部署的实例——全新机器上它会自己克隆一份（GitHub 上的 hongguo-web）。但已有实例时不冲突：

- **端口 8000 已有服务在跑**（无论谁起的）：skill 健康检查通过后直接复用该服务，不重复启动
- **本机已有 hongguo-web 检出**：按探测顺序复用（见下方配置表），不会重复克隆
- skill 克隆的是 GitHub **已推送**版本；hongguo-web 仓库里未推送的本地改动对其他机器不可见

### 全新服务器部署（Ubuntu 示例）

```bash
# 1. 基础依赖：python3 / git / Node 18+
sudo apt update && sudo apt install -y python3 git curl
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash - && sudo apt install -y nodejs

# 2. 部署前网络自检（返回 404 即接口可达）
curl -sS -o /dev/null -w "%{http_code}\n" https://api5-normal-sinfonlineb.fqnovel.com/

# 3. 装 skill 并跑通（首次自动克隆 hongguo-web 并拉起服务）
git clone https://github.com/dake2482/hongguo-dl ~/hongguo-dl
python3 ~/hongguo-dl/scripts/hongguo.py search "兽语"
python3 ~/hongguo-dl/scripts/hongguo.py download <series_id>
```

macOS 同理：`brew install python git node` 后走第 3 步。不需要 AI 宿主也能当纯命令行工具用。

## 配置

| 环境变量 | 默认值 | 说明 |
|---|---|---|
| `HONGGUO_WEB_DIR` | 自动探测 | hongguo-web 检出目录（探测顺序：`../hongguo-web` → `~/hongguo-web` → `~/.hongguo/hongguo-web`，都没有则克隆） |
| `HONGGUO_PORT` | `8000` | 本地服务端口 |

服务日志在 `$TMPDIR/hongguo-web.log`。

## 常见问题

- **下载个别集失败**：任务会列出失败集，重跑同一条 download 命令即可续传。
- **服务起不来**：看日志；端口冲突时换 `HONGGUO_PORT`。
- **搜索不到**：换更短的关键词（去掉标点只搜主干词）。
- **「App 未返回剧集列表（空 data，疑似风控）」**：典型原因是仍在使用已废弃的 `multi_video_detail/preload/v1`。进 hongguo-web 检出目录 `git pull --ff-only`，执行 `hongguo.py stop` 后重跑命令；不要靠轮换设备身份硬试。
- **搜索成功、下载仍空响应**：分集与播放是两条链路。确认新版播放签名文件 `server/src/core/thl-sign.js` 已存在，并重启服务，不能只看版本号。
- **fork 暂未更新时的应急用法**：单独克隆上游，显式指定服务目录、下载目录并关闭自动打开浏览器；先停掉旧实例再运行：

  ```bash
  git clone --depth 1 https://github.com/sunnysky123/hongguo-web.git /tmp/hongguo-web-upstream
  python3 scripts/hongguo.py stop
  HONGGUO_WEB_DIR=/tmp/hongguo-web-upstream \
  HONGGUO_DOWNLOAD_DIR="$HOME/Downloads/hongguo" \
  HG_OPEN_BROWSER=0 \
  python3 scripts/hongguo.py search "剧名"
  ```

- **单集下载一直 running**：停任务并重启服务后，用 `download <series_id> --start N --end N` 补该集；交付前除核对文件数外，可用 ffprobe 逐集检查时长（ffprobe 仅校验用，不是下载依赖）。
- **突然全部空响应/取直链失败**：先按上面两项确认代码与服务进程都已更新，再检查网络。

## 许可

本仓库（skill 编排与脚本）以 [MIT](LICENSE) 发布。

运行时依赖的 [hongguo-web](https://github.com/dake2482/hongguo-web) 为独立项目（GPL-3.0，含上游 [jackotom/hongguo-drama](https://github.com/jackotom/hongguo-drama) 与 [tsukiyo-zero/hongguotv](https://github.com/tsukiyo-zero/hongguotv) 的衍生代码），本仓库不复制其代码，仅在运行时克隆并调用其本地 HTTP API。

本项目仅供个人学习与备份用途，请勿用于再分发；下载内容的版权归权利方所有。

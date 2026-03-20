# Sora2API

<div align="center">

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/fastapi-0.119.0-green.svg)](https://fastapi.tiangolo.com/)
[![Docker](https://img.shields.io/badge/docker-supported-blue.svg)](https://www.docker.com/)

**一个面向当前 Sora 网页端的 OpenAI 兼容 API 服务，包含管理后台、Token 管理与生成面板**

</div>

---


## ✨ 功能特性

### 核心功能
- 🎨 **文生图** - 根据文本描述生成图片
- 🖼️ **图生图** - 基于上传的图片进行创意变换
- 🎬 **文生视频** - 根据文本描述生成视频
- 🎥 **图生视频** - 基于图片生成相关视频
- 📊 **多尺寸支持** - 横屏、竖屏等多种规格
- 🎭 **视频角色功能** - 创建角色，生成角色视频
- 🎬 **Remix 功能** - 基于已有视频继续创作
- 🎥 **分镜功能** - 支持生成分镜视频

### 高级特性
- 🔐 **Token 管理** - 支持多 Token 管理和轮询负载均衡
- 🌐 **代理支持** - 支持 HTTP 和 SOCKS5 代理
- 📝 **详细日志** - 完整的请求/响应日志记录
- 🔄 **异步处理** - 高效的异步任务处理
- 💾 **数据持久化** - SQLite 数据库存储
- 🎯 **OpenAI 兼容** - 完全兼容 OpenAI API 格式
- 🛡️ **安全认证** - API Key 验证和权限管理
- 📱 **Web 管理界面** - 直观的管理后台

---

## 🚀 快速开始

### 前置要求

- Docker 和 Docker Compose（推荐）
- 或 Python 3.8+

### 方式一：Docker 部署（推荐）

#### 标准模式（不使用代理）

```bash
# 克隆项目
git clone https://github.com/Mac-XK/sora.git
cd sora

# 构建并启动服务
docker compose up -d --build

# 查看日志
docker compose logs -f
```

#### WARP 模式（使用代理）

```bash
# 使用 WARP 代理启动
docker compose -f docker-compose.warp.yml up -d --build

# 查看日志
docker compose -f docker-compose.warp.yml logs -f
```

### 方式二：本地部署

```bash
# 克隆项目
git clone https://github.com/Mac-XK/sora.git
cd sora

# 创建虚拟环境
python -m venv venv

# 激活虚拟环境
# Windows
venv\Scripts\activate
# Linux/Mac
source venv/bin/activate

# 安装依赖
pip install -r requirements.txt

# 启动服务
python main.py
```

### 首次启动

服务启动后，访问管理后台进行初始化配置：

- **地址**: http://localhost:8080
- **用户名**: `admin`
- **密码**: `admin`

⚠️ **重要**: 首次登录后请立即修改密码！

---

### 快速参考

| 功能 | 模型 | 说明 |
|------|------|------|
| 文生图 | `gpt-image*` | 使用 `content` 为字符串 |
| 图生图 | `gpt-image*` | 使用 `content` 数组 + `image_url` |
| 文生视频 | `sora-video-*` | 使用 `content` 为字符串 |
| 图生视频 | `sora-video-*` | 使用 `content` 数组 + `image_url` |
| 视频风格 | `sora-video-*` | 在提示词中使用 `{风格ID}` 格式,如 `{anime}提示词` |
| 创建角色 | `avatar-create` | 使用 `content` 数组 + `video_url` |
| 角色生成视频 | `sora-video-*` | 先创建角色，再使用角色继续生成视频 |
| Remix | `sora-video-*` | 在 `content` 中包含 Remix ID |
| 视频分镜 | `sora-video-*` | 在 `content` 中使用```[时长s]提示词```格式触发 |
| 提示词优化 | `prompt-enhance-*` | 将简单提示词扩展为详细的电影级提示词 |

---

### API 调用

#### 基本信息（OpenAI标准格式，需要使用流式）

- **端点**: `http://localhost:8080/v1/chat/completions`
- **认证**: 在请求头中添加 `Authorization: Bearer YOUR_API_KEY`
- **默认 API Key**: `han1234`（建议修改）

#### 支持的模型

**图片模型**

| 模型 | 说明 | 尺寸 |
|------|------|------|
| `gpt-image` | 文生图（正方形） | 360×360 |
| `gpt-image-landscape` | 文生图（横屏） | 540×360 |
| `gpt-image-portrait` | 文生图（竖屏） | 360×540 |

**视频模型**

当前项目已经按 Sora 网页端的实际参数适配为 `sora-video-方向-时长-清晰度` 命名。

已接入的视频参数维度：

- 方向：`portrait` / `landscape`
- 时长：`5s` / `10s` / `15s` / `20s`
- 清晰度：`360p` / `480p` / `720p` / `1080p`

示例模型：

| 模型 | 说明 |
|------|------|
| `sora-video-portrait-5s-360p` | 竖屏 5 秒 360p |
| `sora-video-portrait-20s-720p` | 竖屏 20 秒 720p |
| `sora-video-landscape-10s-480p` | 横屏 10 秒 480p |
| `sora-video-landscape-20s-1080p` | 横屏 20 秒 1080p |

> **注意：** 具体账号是否允许某个清晰度/时长组合，取决于当前账号权限和上游实时限制。网页端能看到选项，不代表每个组合都始终可创建。

> **兼容说明：** 文档和面板优先推荐使用 `sora-video-*` 新模型名；旧的 `sora2-*` 名称仅保留给兼容调用。

**提示词优化模型**

将简单提示词扩展为详细的电影级提示词，包含场景设置、镜头运动、光影效果、分镜描述等。

| 模型 | 扩展级别 | 时长 | 说明 |
|------|---------|------|------|
| `prompt-enhance-short-10s` | 简短 | 10秒 | 生成简洁的增强提示词 |
| `prompt-enhance-short-15s` | 简短 | 15秒 | 生成简洁的增强提示词 |
| `prompt-enhance-short-20s` | 简短 | 20秒 | 生成简洁的增强提示词 |
| `prompt-enhance-medium-10s` | 中等 | 10秒 | 生成中等长度的增强提示词 |
| `prompt-enhance-medium-15s` | 中等 | 15秒 | 生成中等长度的增强提示词 |
| `prompt-enhance-medium-20s` | 中等 | 20秒 | 生成中等长度的增强提示词 |
| `prompt-enhance-long-10s` | 详细 | 10秒 | 生成详细的增强提示词 |
| `prompt-enhance-long-15s` | 详细 | 15秒 | 生成详细的增强提示词 |
| `prompt-enhance-long-20s` | 详细 | 20秒 | 生成详细的增强提示词 |

**特点：**
- 支持流式和非流式响应
- 自动生成包含PRIMARY、SETTING、LOOK、CAMERA、LIGHT等专业电影术语的提示词
- 包含详细的分镜描述（时间轴、镜头运动、焦点、光影）
- 可直接用于视频生成模型

#### 请求示例

**文生图**

```bash
curl -X POST "http://localhost:8080/v1/chat/completions" \
  -H "Authorization: Bearer han1234" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-image",
    "messages": [
      {
        "role": "user",
        "content": "一只可爱的小猫咪"
      }
    ],
    "stream": true
  }'
```

**图生图**

```bash
curl -X POST "http://localhost:8080/v1/chat/completions" \
  -H "Authorization: Bearer han1234" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-image",
    "messages": [
      {
        "role": "user",
        "content": [
          {
            "type": "text",
            "text": "将这张图片变成油画风格"
          },
          {
            "type": "image_url",
            "image_url": {
              "url": "data:image/png;base64,<base64_encoded_image_data>"
            }
          }
        ]
      }
    ],
    "stream": true
  }'
```

**提示词优化（流式）**

```bash
curl -X POST "http://localhost:8080/v1/chat/completions" \
  -H "Authorization: Bearer han1234" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "prompt-enhance-medium-10s",
    "messages": [
      {
        "role": "user",
        "content": "猫猫"
      }
    ],
    "stream": true
  }'
```

**提示词优化（非流式）**

```bash
curl -X POST "http://localhost:8080/v1/chat/completions" \
  -H "Authorization: Bearer han1234" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "prompt-enhance-long-15s",
    "messages": [
      {
        "role": "user",
        "content": "一只橘猫在窗台玩耍"
      }
    ],
    "stream": false
  }'
```

**文生视频**

```bash
curl -X POST "http://localhost:8080/v1/chat/completions" \
  -H "Authorization: Bearer han1234" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sora-video-landscape-10s-360p",
    "messages": [
      {
        "role": "user",
        "content": "一只小猫在草地上奔跑"
      }
    ],
    "stream": true
  }'
```

**图生视频**

```bash
curl -X POST "http://localhost:8080/v1/chat/completions" \
  -H "Authorization: Bearer han1234" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sora-video-landscape-10s-360p",
    "messages": [
      {
        "role": "user",
        "content": [
          {
            "type": "text",
            "text": "这只猫在跳舞"
          },
          {
            "type": "image_url",
            "image_url": {
              "url": "data:image/png;base64,<base64_encoded_image_data>"
            }
          }
        ]
      }
    ],
    "stream": true
  }'
```

> **说明：**
> - 图生视频请使用 `content` 数组，并传入 `image_url`
> - 图片建议使用 `jpeg` / `png` / `webp`
> - 当前项目已对齐 Sora 网页端的图片上传流程；`jpeg` 不需要手动改成 `png`

**视频Remix（基于已有视频继续创作）**

* 提示词内包含remix分享链接或id即可

```bash
curl -X POST "http://localhost:8080/v1/chat/completions" \
  -H "Authorization: Bearer han1234" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sora-video-landscape-10s-360p",
    "messages": [
      {
        "role": "user",
        "content": "https://sora.chatgpt.com/p/s_68e3a06dcd888191b150971da152c1f5改成水墨画风格"
      }
    ],
    "stream": true
  }'
```

### 图生视频调试示例

当你怀疑“文生视频可以，图生视频失败”时，推荐先用最小 `curl` 请求直接调接口，这样可以快速区分：

- 是前端页面问题
- 是图片上传问题
- 还是上游账号/并发/分辨率限制

先把图片转成 Base64：

```bash
IMAGE_B64=$(base64 < image.jpg | tr -d '\n')
```

再直接调图生视频：

```bash
curl -N -X POST "http://localhost:8080/v1/chat/completions" \
  -H "Authorization: Bearer han1234" \
  -H "Content-Type: application/json" \
  -d "{
    \"model\": \"sora-video-portrait-5s-360p\",
    \"stream\": true,
    \"messages\": [
      {
        \"role\": \"user\",
        \"content\": [
          {
            \"type\": \"text\",
            \"text\": \"让图片动起来\"
          },
          {
            \"type\": \"image_url\",
            \"image_url\": {
              \"url\": \"data:image/jpeg;base64,${IMAGE_B64}\"
            }
          }
        ]
      }
    ]
  }"
```

如果你只是想快速验证图片上传链路是否正常，看到下面两段输出就说明“图片上传”已经过了，后面的问题通常是上游任务限制而不是图片本身：

```text
**Image Upload Begins**
Image uploaded successfully. Proceeding to generation...
```

### 图生视频排错

如果带图视频失败，优先看这几类情况：

1. `too_many_concurrent_tasks`
   表示该账号当前已有任务在生成中，需要等现有任务结束后再试。

2. `resolution_disabled`
   表示当前账号或上游暂时不支持所选分辨率。建议切换到其它清晰度后重试。

3. `user_error`
   表示当前账号、模型、图片参数组合被上游拒绝。通常不是图片解析失败，而是上游任务创建后被拒绝。

管理后台排查建议：

- 打开“请求日志”，查看最近一条 `generate_video`
- 如果 `status_code = -1`，说明任务还在处理中或排队中
- 如果 `status_code = 400 / 429 / 500`，直接查看详情里的错误信息
- 如果任务表显示失败，但日志里只有 `Generation failed`，建议升级到最新代码，当前版本会把 `user_error / resolution_disabled / too_many_concurrent_tasks` 写回日志

账号限制说明：

- `ChatGPT Free` 账号的带图视频限制最多，最容易碰到并发和参数限制
- 是否支持某个清晰度、时长、图生视频组合，取决于上游实时权限，不是静态固定值
- 同一个账号在官网能排队，不代表 API 侧任意时刻也能立即再创建一个新任务

**视频分镜**

* 示例触发提示词：
  ```[5.0s]猫猫从飞机上跳伞 [5.0s]猫猫降落 [10.0s]猫猫在田野奔跑```
* 或
  ```text
  [5.0s]猫猫从飞机上跳伞
  [5.0s]猫猫降落
  [10.0s]猫猫在田野奔跑
  ```

```bash
curl -X POST "http://localhost:8080/v1/chat/completions" \
  -H "Authorization: Bearer han1234" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sora-video-landscape-10s-360p",
    "messages": [
      {
        "role": "user",
        "content": "[5.0s]猫猫从飞机上跳伞 [5.0s]猫猫降落 [10.0s]猫猫在田野奔跑"
      }
    ],
    "stream": true
  }'
```

### 视频风格功能

Sora2API 支持**视频风格**功能，可以为生成的视频应用预设风格。

#### 使用方法

在提示词中使用 `{风格ID}` 格式指定风格，系统会自动提取并应用该风格。

#### 支持的风格

| 风格ID | 显示名称 | 说明 |
|--------|----------|------|
| `festive` | Festive | 节日风格 |
| `kakalaka` | 🪭👺 | 混沌风格 |
| `news` | News | 新闻风格 |
| `selfie` | Selfie | 自拍风格 |
| `handheld` | Handheld | 手持风格 |
| `golden` | Golden | 金色风格 |
| `anime` | Anime | 动漫风格 |
| `retro` | Retro | 复古风格 |
| `nostalgic` | Vintage | 怀旧风格 |
| `comic` | Comic | 漫画风格 |

#### 示例

**使用动漫风格生成视频**

```bash
curl -X POST "http://localhost:8080/v1/chat/completions" \
  -H "Authorization: Bearer han1234" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sora-video-landscape-10s-360p",
    "messages": [
      {
        "role": "user",
        "content": "{anime}一只小猫在草地上奔跑"
      }
    ],
    "stream": true
  }'
```

**使用复古风格生成视频**

```bash
curl -X POST "http://localhost:8080/v1/chat/completions" \
  -H "Authorization: Bearer han1234" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sora-video-landscape-10s-360p",
    "messages": [
      {
        "role": "user",
        "content": "{retro}城市街道夜景"
      }
    ],
    "stream": true
  }'
```

**在Remix中使用风格**

```bash
curl -X POST "http://localhost:8080/v1/chat/completions" \
  -H "Authorization: Bearer han1234" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sora-video-landscape-10s-360p",
    "messages": [
      {
        "role": "user",
        "content": "{comic}https://sora.chatgpt.com/p/s_68e3a06dcd888191b150971da152c1f5改成漫画风格"
      }
    ],
    "stream": true
  }'
```

**注意事项**
- 风格标记 `{风格ID}` 可以放在提示词的任意位置
- 系统会自动提取风格ID并从提示词中移除风格标记
- 如果不指定风格，将使用默认风格生成

### 视频角色功能

Sora2API 支持**视频角色生成**功能。

#### 功能说明

- **角色创建**：使用 `avatar-create` 模型上传视频，创建角色卡
- **角色生成视频**：先创建角色卡，再在普通 `sora-video-*` 模型里通过 `@username` 使用角色继续生成视频

> **当前推荐流程：**
> 1. 先创建角色卡
> 2. 记下返回的 `username`
> 3. 再用普通视频模型，在提示词里写 `@username`

> **注意：**
> - 角色卡创建素材建议使用真实、清晰、主体明确、带音轨的短视频
> - 纯色测试视频、无音轨视频、异常素材很容易被上游拒绝
> - 角色卡创建成功后，前端面板也可以直接在左侧角色卡列表里挂载，不一定非要手写 `@username`

#### API调用（OpenAI标准格式，需要使用流式）

**场景 1：创建角色卡**

上传视频提取角色信息，获取角色名、`character_id`、`cameo_id`。

```bash
VIDEO_B64=$(base64 < role.mp4 | tr -d '\n')

curl -N -X POST "http://localhost:8080/v1/chat/completions" \
  -H "Authorization: Bearer han1234" \
  -H "Content-Type: application/json" \
  -d "{
    \"model\": \"avatar-create\",
    \"messages\": [
      {
        \"role\": \"user\",
        \"content\": [
          {
            \"type\": \"video_url\",
            \"video_url\": {
              \"url\": \"data:video/mp4;base64,${VIDEO_B64}\"
            }
          }
        ]
      }
    ],
    \"stream\": true
  }"
```

成功时会在流式响应里看到类似内容：

```text
角色创建成功，角色名@your_username
Character ID：...
Cameo ID：...
```

**场景 2：使用角色卡生成视频**

角色卡创建成功后，使用普通视频模型，并在提示词里带上 `@username`。

```bash
curl -X POST "http://localhost:8080/v1/chat/completions" \
  -H "Authorization: Bearer han1234" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sora-video-portrait-5s-360p",
    "messages": [
      {
        "role": "user",
        "content": "@your_username 角色做一个跳舞的动作"
      }
    ],
    "stream": true
  }'
```

**场景 3：通过 generation_id 创建角色卡**

如果你已经有一个成功视频的 `generation_id`（如 `gen_xxx`），也可以直接创建角色卡：

```bash
curl -X POST "http://localhost:8080/v1/chat/completions" \
  -H "Authorization: Bearer han1234" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "avatar-create",
    "messages": [
      {
        "role": "user",
        "content": "gen_xxx"
      }
    ],
    "stream": true
  }'
```

#### 角色卡调试建议

- 如果返回 `Failed to extract audio`
  说明视频缺少可提取音轨，建议换一个带音轨的真实视频样本

- 如果返回 `Upload may violate our content policies`
  说明素材被上游内容策略拒绝，建议换真实、清晰、主体明确的短视频

- 如果返回 `No available tokens for character creation`
  说明当前没有可用视频 token，先去管理台确认 token 是否处于活跃状态

---

## 📄 许可证

本项目采用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

---

## 🙏 致谢
* 感谢 [@庚崽](https://github.com/genz27) 提供的POW验证解决方案
* 感谢 [@星火集市~小鑫学渣(93418328)](http://linggan10s.shop/) 提供的新的pow验证解决方案
感谢所有贡献者和使用者的支持！

---

## 📞 联系方式

- 提交 Issue：[GitHub Issues](https://github.com/Mac-XK/sora/issues)
- 讨论：[GitHub Discussions](https://github.com/Mac-XK/sora/discussions)

---

**⭐ 如果这个项目对你有帮助，请给个 Star！**

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=Mac-XK/sora&type=date&legend=top-left)](https://www.star-history.com/#Mac-XK/sora&type=date&legend=top-left)

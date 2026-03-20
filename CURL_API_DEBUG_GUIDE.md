# Sora2API Curl 调试文档

这份文档只面向接口调用与调试。

适用场景：

- 开发者需要快速验证接口是否可用
- 排查“文生视频可以、图生视频失败”等问题
- 用最小成本复现角色卡创建与角色视频生成链路

默认假设：

- 服务地址：`http://localhost:8080`
- API Key：`han1234`
- 接口使用 OpenAI 兼容格式：`POST /v1/chat/completions`
- 视频/图片建议使用流式：`"stream": true`

## 1. 环境变量

先在终端里设置这两个变量，后面的命令都直接复用：

```bash
export BASE_URL="http://localhost:8080"
export API_KEY="han1234"
```

如果要看流式输出，建议统一加 `-N`：

```bash
curl -N -X POST "${BASE_URL}/v1/chat/completions" ...
```

## 2. 文生视频

最小文生视频示例：

```bash
curl -N -X POST "${BASE_URL}/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sora-video-portrait-5s-360p",
    "stream": true,
    "messages": [
      {
        "role": "user",
        "content": "两只鹦鹉站在树枝上对话，镜头缓慢推进。"
      }
    ]
  }'
```

常见可替换模型：

- `sora-video-portrait-5s-360p`
- `sora-video-landscape-10s-360p`
- `sora-video-landscape-15s-480p`
- `sora-video-portrait-20s-720p`

## 3. 图生视频

先把图片转成 Base64：

```bash
export IMAGE_PATH="image.jpg"
export IMAGE_B64=$(base64 < "${IMAGE_PATH}" | tr -d '\n')
```

如果你的图片不是 `jpg/jpeg`，请按扩展名改 MIME：

- `jpg/jpeg` -> `image/jpeg`
- `png` -> `image/png`
- `webp` -> `image/webp`

最小图生视频示例：

```bash
curl -N -X POST "${BASE_URL}/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY}" \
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
            \"text\": \"让图片动起来，增加轻微镜头运动。\"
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

判断图生视频的关键调试点：

- 如果流式返回里出现：

```text
**Image Upload Begins**
Image uploaded successfully. Proceeding to generation...
```

说明图片上传链路已经正常。

- 如果失败，优先看这几类错误：
  - `too_many_concurrent_tasks`
    当前账号已有任务在生成中
  - `resolution_disabled`
    当前账号或上游暂不支持该分辨率
  - `user_error`
    当前账号、模型、图生视频参数组合被上游拒绝

## 4. 视频 Remix

如果你已经有公开视频分享链接或分享 ID，可以直接做 Remix。

示例 1：直接传分享链接

```bash
curl -N -X POST "${BASE_URL}/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sora-video-landscape-10s-360p",
    "stream": true,
    "messages": [
      {
        "role": "user",
        "content": "https://sora.chatgpt.com/p/s_68e3a06dcd888191b150971da152c1f5 改成水墨画风格"
      }
    ]
  }'
```

示例 2：只传分享 ID

```bash
curl -N -X POST "${BASE_URL}/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sora-video-landscape-10s-360p",
    "stream": true,
    "messages": [
      {
        "role": "user",
        "content": "s_68e3a06dcd888191b150971da152c1f5 改成漫画风格"
      }
    ]
  }'
```

## 5. 创建角色卡

角色卡创建请使用 `avatar-create` 模型。

推荐素材要求：

- `mp4` 最稳
- 时长建议 `3-10 秒`
- 主体清晰
- 最好带音轨
- 不建议使用纯色测试视频、无音轨视频、异常合成素材

先把视频转成 Base64：

```bash
export VIDEO_PATH="role.mp4"
export VIDEO_B64=$(base64 < "${VIDEO_PATH}" | tr -d '\n')
```

最小角色卡创建示例：

```bash
curl -N -X POST "${BASE_URL}/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d "{
    \"model\": \"avatar-create\",
    \"stream\": true,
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
    ]
  }"
```

如果创建成功，流式输出里通常能看到类似内容：

```text
角色创建成功，角色名@your_username
Character ID：...
Cameo ID：...
```

## 6. 通过 generation_id 创建角色卡

如果你已经有成功视频的 `generation_id`，也可以直接创建角色卡。

```bash
curl -N -X POST "${BASE_URL}/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "avatar-create",
    "stream": true,
    "messages": [
      {
        "role": "user",
        "content": "gen_xxx"
      }
    ]
  }'
```

## 7. 使用角色卡生成视频

角色卡创建完成后，使用普通视频模型，在提示词里引用 `@username`。

最小示例：

```bash
curl -N -X POST "${BASE_URL}/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sora-video-portrait-5s-360p",
    "stream": true,
    "messages": [
      {
        "role": "user",
        "content": "@your_username 角色对镜头挥手，然后微笑。"
      }
    ]
  }'
```

如果你想让角色参与图生视频，也可以把角色和图片同时放进提示链路：

```bash
curl -N -X POST "${BASE_URL}/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY}" \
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
            \"text\": \"@your_username 从静止画面中走出来并看向镜头。\"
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

## 8. 常见调试命令

### 8.1 只看 HTTP 状态

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  -H "Authorization: Bearer ${API_KEY}" \
  "${BASE_URL}/v1/models"
```

### 8.2 查看非流式可用性检查

适合先看账号/模型能不能过基础校验：

```bash
curl -X POST "${BASE_URL}/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sora-video-portrait-5s-360p",
    "stream": false,
    "messages": [
      {
        "role": "user",
        "content": "测试视频生成"
      }
    ]
  }'
```

### 8.3 让 curl 输出更完整

```bash
curl -v -N -X POST "${BASE_URL}/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sora-video-portrait-5s-360p",
    "stream": true,
    "messages": [
      {
        "role": "user",
        "content": "测试视频生成"
      }
    ]
  }'
```

## 9. 常见错误与处理

### `too_many_concurrent_tasks`

当前账号已有任务在生成中。

处理建议：

- 等现有任务完成后重试
- 换一枚没有占并发的 token

### `resolution_disabled`

当前账号或上游暂不支持该分辨率。

处理建议：

- 切换到 `480p` / `720p` / `1080p` 或更低可用清晰度
- 参考请求日志确认实际返回的 `requested_resolution`

### `user_error`

当前账号、模型、图生视频参数组合被上游拒绝。

处理建议：

- 调整时长、分辨率、方向
- 对图生视频优先使用真实图片，不用异常素材

### `Failed to extract audio`

角色卡创建素材没有可提取音轨。

处理建议：

- 换带音轨的视频样本
- 不要用纯色视频或只有视频轨的空白样本

### `Upload may violate our content policies`

角色卡创建素材被上游内容策略拒绝。

处理建议：

- 换真实、清晰、主体明确的短视频
- 避免纯色测试视频、明显异常素材、过度合成内容

### `No available tokens for character creation`

当前没有可用视频 token。

处理建议：

- 去管理后台确认 token 是否处于“活跃”状态
- 确认 `video_enabled = true`
- 确认该 token 没有因为错误阈值被自动禁用

## 10. 管理台排错建议

如果 curl 调用失败，优先去管理台看“请求日志”：

- `status_code = -1`
  任务还在处理中或排队中

- `status_code = 200`
  任务成功，可以在详情里取 `result_urls`

- `status_code = 400 / 429 / 500`
  直接看详情里的 `response_body`

建议重点关注：

- `too_many_concurrent_tasks`
- `resolution_disabled`
- `user_error`
- `Failed to extract audio`
- `Upload may violate our content policies`

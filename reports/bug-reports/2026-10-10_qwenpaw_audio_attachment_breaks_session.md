# 缺陷报告：Agent 发送音频附件后，会话内**所有**后续请求持续 400

| 项 | 值 |
|---|---|
| **报告日期** | 2026-10-10 |
| **框架** | QwenPaw 2.2.1（Windows 10 x64 桌面版） |
| **渠道** | QQ 机器人 · c2c 私聊 |
| **模型侧** | OpenAI 兼容端点（DashScope 兼容模式） |
| **严重度** | 🔴 高 —— 会话级永久失效，用户视角为「机器人失联」 |
| **触发工具** | `SendFileToUser` |

---

## 1. 摘要

Agent 通过 `SendFileToUser` 向用户发送一个 **`.wav` 音频**后，该工具结果会以如下形式留在会话上下文中：

```json
{
  "type": "data",
  "source": {
    "type": "url",
    "url": "file:///C:/<path>/test_tts.wav",
    "media_type": "audio/wav"
  },
  "name": "test_tts.wav"
}
```

此后**该会话的每一次模型请求**都返回 HTTP 400：

```json
{"error":{"code":"invalid_parameter_error","param":null,
"message":"The provided URL does not appear to be valid. Ensure it is correctly formatted.",
"type":"invalid_request_error"}}
```

关键特征：**故障随上下文持续**。不只是「发音频那一轮失败」——之后用户发来的**任何**消息（包括纯文字）都失败；重启进程也不恢复，必须清除该上下文块。

---

## 2. 现象（用户视角）

- 用户正常发消息，机器人**完全无回复**（不报错给用户，只静默失败）
- 该状态会一直持续，用户反复追问同样得不到任何响应
- 非技术用户无法自查、无法自行恢复

---

## 3. 复现步骤

1. 在会话中让 Agent 生成一个音频文件（例如用系统 TTS 合成一段 `.wav`）
2. Agent 调用 `SendFileToUser` 把该 `.wav` 发给用户
3. 渠道侧发送**成功**（日志：`qq: sent c2c media (ContentType.AUDIO) to <openid>`）
4. 从下一条消息开始，该会话**所有**请求 400

---

## 4. 证据

### 4.1 时间戳咬合（同一会话）

```
18:22:25  INFO  qq: sent c2c media (ContentType.AUDIO) to <openid>   ← 音频发送成功
18:22:26  ERROR runtime: unhandled error session=<sess>: invalid_parameter_error
                  "The provided URL does not appear to be valid."     ← 1 秒后首次报错
18:27:49  ERROR 同上（用户下一条消息）
23:18:25 / 23:19:23 / 23:20:56 / 23:21:03  ERROR 同上（4 条纯文字消息，全部失败）
```

该错误在本机历史上**仅出现过 12 次，全部集中在同一个会话**，且**全部发生在这次音频发送之后**。

### 4.2 对照实验（同一会话内，上下文中共存三类媒体块）

| 上下文中的块 | `media_type` | 该块之后的请求 |
|---|---|---|
| 文档 ×2 | `application/vnd.openxmlformats-officedocument.wordprocessingml.document` | ✅ 正常（该块入上下文后仍成功跑通多轮） |
| 图片 ×5 | `image/jpeg`（base64） | ✅ 正常（同一模型、同一会话成功跑通） |
| **音频 ×1** | **`audio/wav`** | ❌ **之后全部 400** |

结论：**不是 `file://` 本身的问题，也不是图片或模型能力问题**——触发点与这个 `audio/wav` 块强相关。

另外核查：5 张 base64 图片全部完整可解（JPEG SOI/EOI 齐全、300–420 KB），不存在图片截断导致的伪 URL 错误。

---

## 5. 影响

- **会话级永久失效**：一个会话被污染后，该会话内所有请求不可用
- 无自动恢复路径（进程重启无效，因为坏块被持久化在会话状态文件里）
- 无声失败：渠道侧不向用户报错，用户只会觉得「机器人不理我」——**故障可长时间不被发现**
- 修复需要人工编辑会话状态文件（见第 7 节）

---

## 6. 建议修复方向

1. **模型请求组装阶段**：对非文本/非图片的本地 `file://` 数据块做降级处理，不要原样把 URL 序列化进请求。例如替换为一行文本占位：`[已发送文件：test_tts.wav]`。
2. **对 `audio/*` 类型默认不回传上下文**：历史消息里的音频对后续推理没有价值，可以直接跳过。
3. **发送类工具的结果契约**：`SendFileToUser` 的结果建议只回传「已发送 + 文件名/媒体类型」，不携带可直接取用的 URL，从源头避免此类污染。
4. **客户端侧前置校验**：既然模型服务端只接受 `http(s)://` 或合法 `data:` URI，客户端在序列化前应做校验并转换（如本地文件转 `data:` URI），失败时降级而不是把请求打出去。
5. **可观测性**：这类「会话被污染 → 后续全失败」的情况值得在渠道层给出显式提示（现在完全是静默失败）。

---

## 7. 临时恢复方法（用户侧 / 运维侧）

> 仅作现场处置，非根治。

1. 备份会话状态文件（ZIP/副本），记录大小与 MD5
2. 在会话状态中找到 `source.media_type == "audio/wav"` 的数据块，**只摘除该元素**（保留同一 tool_result 的文本部分，如 `"File sent successfully."`，以维持结构合法）
3. 校验：JSON 可解析、上下文块数不变、其余字段逐字节等价
4. 该会话即可恢复；否则应新建会话

---

## 8. 附带发现：技能 Frontmatter 缺失会导致技能被**整体跳过**

同类「元数据非法 → 静默/半静默失效」问题：

工作区 `skills/*/SKILL.md` 若首行不是 `---`，**或缺少结束的 `---` 分隔线**（例如在 `description:` 后直接接正文），该技能会被直接跳过：

```
ERROR qwenpaw\agents\skill_system\registry.py:1310
  Skipping skill '<name>' in workspace <ws>: SKILL.md is missing a bounded YAML frontmatter header
```

```
ERROR ... Skipping skill '<name>': SKILL.md frontmatter is invalid:
  while scanning a block scalar ... did not find expected comment or line break
```

- 本机统计：**3 个工作区共 57 个技能**受影响（44 / 12 / 2），其中部分因日志噪音被长期忽视
- 建议：
  - 文档中把 `name` / `description` frontmatter 明确为 **必填**
  - 对缺 frontmatter 的技能给出更醒目的提示，或提供自动迁移/补全
  - 另一个易踩的坑：`description` 未闭合双引号（`description: "…` 缺少结尾 `"`）同样导致整块解析失败

---

## 9. 环境信息（脱敏）

| 项 | 值 |
|---|---|
| QwenPaw | 2.2.1 |
| OS | Windows 10 (AMD64) |
| 渠道 | QQ 机器人，c2c 私聊 |
| 内容块命中位置 | `agent.state.context[*].content[*].output[0]`（`SendFileToUser` 的 tool_result） |
| 错误来源 | `runtime/runtime.py` → `channels/base.py`（`_stream_with_tracker failed`） |

> 说明：QwenPaw 2.2.1 为打包分发（二进制），未能逐行核对请求组装源码；第 6 节的「序列化把 `file://` 当 URL 发出」为**基于对照实验的推断**（证据见第 4 节），非源码级确认。

---

## 10. 相关：同一根因家族的另一种表现

本机此前已单独观察到**同一类病灶**——非文本 `data` 块不参与上下文裁剪：发图 / 发文件类工具（`view_image`、`send_file_to_user`）在工具结果里留下的媒体块会长期驻留会话状态，**每轮对话都被重新计入输入**，导致会话文件与 token 消耗单调增长。

本次报告的是同一根因家族中**更严重的一种表现**：不再只是「体积膨胀」，而是**直接把会话打挂（HTTP 400，且不可自愈）**。两者的共同点是「非文本 data 块被原样带进后续每一次请求」，因此第 6 节的 1–3 条修复方向（请求组装阶段降级 / 按类型跳过 / 收紧发送类工具的结果契约）对两种表现应当同时有效。

> 该家族问题的上游确认与独立复现材料已在本机单独留档，尚未对外提交。

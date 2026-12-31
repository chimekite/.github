<a href="https://www.chimekite.com/"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/wind-small.png"><img src="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/wind.png" width="100%" alt="鸣鸢 ChimeKite · 一风起，万象生。水墨江面上，纸鸢的红线牵起声波与一帧帧画面。"></picture></a>

<p align="center"><a href="https://www.chimekite.com/platform.html"><strong>技术平台</strong></a>　·　<a href="https://www.chimekite.com/developers.html">开发文档</a>　·　<a href="https://www.chimekite.com/deployment.html">接入与部署</a>　·　<a href="https://www.chimekite.com/product.html">桌面工作台</a>　·　<a href="https://www.chimekite.com/about.html">理念与承诺</a></p>

## 让个人和企业真正拥有自己的 AI

**鸣鸢 ChimeKite 提供可自主部署的多模态 AI 平台和桌面工作台。** 开发者通过统一接口接入推理、训练和评测。个人和小团队可以直接在工作台里试用模型、处理资料、制作作品，用自己的样本检验效果。

模型服务会下线，应用也会换。一个人纠正过的记忆、一支团队多年积累的判断标准，应当独立于任何一家服务商长期保存。

**[鸣鸢始终站在数据持有者一边。](https://www.chimekite.com/about.html#principles)** 我们希望在你和各种 AI 服务之间守住一道边界。你决定哪些资料可以离开本机，哪些内容可以用于训练。应用只需要一段配音，就只交付音频，原声和模型仍由你保管。这份选择权，也包括带着自己的积累离开鸣鸢。

[浏览八类作业示例](https://www.chimekite.com/developers.html#jobs)　·　[探索应用场景](https://www.chimekite.com/solutions.html)　·　[联系团队](mailto:support@chimekite.com)

## 技术平台

[![鸣鸢整体架构。应用接入、任务编排、多模态能力、资源调度、推理与训练、混合部署，贯穿资产管理和授权治理。](https://www.chimekite.com/platform/architecture.png)](https://www.chimekite.com/platform.html#architecture)

### 一套接口，多种模型和运行环境

应用提交要完成的任务。鸣鸢根据操作、模型版本、素材许可和可用设备安排执行。团队可以分别选择应用、模型和算力，保留自己的资料库。

| 你要做的事 | 鸣鸢如何支持 |
| --- | --- |
| [把模型接进应用](https://www.chimekite.com/developers.html#models) | 文本生成、向量化、语音识别与合成、图像理解与生成、视频和音乐生成共用作业接口。平台适配 Native、vLLM 和 ComfyUI。更换输入输出兼容的模型时，应用沿用原有调用。 |
| [训练和比较模型](https://www.chimekite.com/platform.html#evaluation) | 通过插件接入训练框架，记录数据集、模型和配方版本。用独立样本比较新旧版本，保留分歧和改判依据，决定是否切换。 |
| [选择算力和存储](https://www.chimekite.com/platform.html#resources) | 敏感资料在本机或内网处理。需要临时 GPU 时，只向获准的节点提供任务所需的样本，把训练断点和模型写回自有存储。 |
| [控制资料的用途](https://www.chimekite.com/platform.html#permissions) | 受控素材库按使用者、用途和有效期检查许可。允许转写一段录音，不代表允许用它训练声音模型。撤回后阻止后续调用。 |

[十二个核心组件](https://www.chimekite.com/platform.html#components)　·　[部署指南](https://www.chimekite.com/developers.html#install)　·　[运行诊断](https://www.chimekite.com/developers.html#diagnose)

### 接入示例 · 阅读器怎样取得一段配音

阅读器提交获准的文稿和音色编号，在自己的播放器里播放生成的音频。原始录音和声音模型留在部署方的环境里。

下面的请求对应 [语音合成示例](https://www.chimekite.com/developers.html?operation=tts.synthesize.v1#jobs)。在线可直接查看请求和返回字段。实际调用需要部署方提供网关地址、访问令牌和已授权的素材编号。

```json
{
  "operation": "tts.synthesize.v1",
  "route": {"execution": "local"},
  "input": {
    "text_id": "script_asset",
    "voice_id": "voice_asset",
    "language": "zh",
    "format": "wav"
  }
}
```

1. 每次请求都携带 `Authorization: Bearer <token>`。先用 `GET /v1/capabilities` 确认网关已为当前账号开放语音合成。
2. 替换文稿和音色编号，以 `POST /v1/jobs` 提交 JSON，附上 `Idempotency-Key`。重试同一请求时沿用原值。
3. 用返回的 `job_id` 查询 `GET /v1/jobs/{job_id}`。状态为 `succeeded` 后，将 `output.audio_id` 代入 `GET /v1/assets/{asset_id}/content`，下载 WAV。

网关令牌标识调用者。文稿需要 `synthesize` 许可，音色需要 `use_voice` 许可。这里的 `local` 指网关所在的本地部署环境。配音完成后，可在哪些渠道发行由权利人另行决定。

<a href="https://www.chimekite.com/deployment.html"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/deployments-small.png"><img src="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/deployments.png" width="100%" alt="自部署让企业资料留在内网。混合部署可按需租用 GPU 并将训练成果存回自有存储。云端托管适合随访问量扩容的在线服务。"></picture></a>

## 桌面工作台

**macOS · Windows · Linux 专机　｜　内测**

[通用场景](https://www.chimekite.com/product.html#multimodal)里，每项任务可以分别选择已经接入的模型和运行位置。你可以在本机转写访谈，核对原话后，只把获准的段落交给另一台服务器整理成稿。换一种模型试试，也不用自己写接入代码。

[![通用场景 · 从检修记录中提取故障原因和处理办法](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-general.png)](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-general.png)

| [多模态创作](https://www.chimekite.com/product.html#character) | [模型训练](https://www.chimekite.com/product.html#training) |
| --- | --- |
| [![内容创作 · 离线编排文稿和分镜](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-creative.png)](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-creative.png) | [![训练中心 · 导入数据集和选择训练计划](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-train.png)](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-train.png) |
| 离线编排文稿和分镜，连接模型后按角色逐段配音。 | 导入样本，选择训练计划，跟踪进度，再用留出的样本检验效果。 |

### 专属智能 · 用自己的经验检验下一代模型

[![老周和同事在车间核对维修记录](https://www.chimekite.com/stories/factory.webp)](https://www.chimekite.com/solutions.html#choice)

老师傅老周给两个模型看了一张工单。“更换轴承后，异响**一度**消失。”一个建议结单，另一个追问有没有复发。当天晚上，这台机器又报了修。

老周把这次误判和原因写进训练样本，另留一批没参加训练的工单，专门检查模型会不会把暂时好转当成修复。下一代模型发布时，团队已有一套自己的考题，可以逐项比较漏判、耗时和费用。

[模型训练](https://www.chimekite.com/product.html#training)　·　[评测方法](https://www.chimekite.com/developers.html#evaluate)　·　[多模态创作](https://www.chimekite.com/solutions.html#production)

## 数字记忆、数字分身与数字授权

<p align="center"><a href="https://www.chimekite.com/solutions.html#scenarios"><img width="49%" alt="外婆指着曾经的桂花塘，讲述学校的来历" src="https://www.chimekite.com/stories/pond.webp"></a> <a href="https://www.chimekite.com/solutions.html#identity"><img width="49%" alt="爷爷与孩子在窗边读故事书。第二本书的声音授权，由爷爷重新决定。" src="https://www.chimekite.com/stories/voice.webp"></a></p>

**[数字记忆](https://www.chimekite.com/solutions.html#scenarios) · 规划中**　从不同应用导入有权保留的对话、笔记和项目记录，把原话、模型推断和本人确认的事实分开。外婆说的“桂花塘”曾被误写成“桂花堂”。换了应用，家人依然能听见她解释这个地名的原声，知道谁改了这个字、为什么改。

**[数字分身](https://www.chimekite.com/solutions.html#identity) · 规划中**　为自己或同意参与的家人维护一份随时间更新的数字身份，记录声音、形象、经历、表达习惯和判断方式。也可以用照片、叫声和动作记录宠物。借用一个人的声音、表达他的观点、代他行事，各有独立的授权边界。

**[数字授权](https://www.chimekite.com/solutions.html#connections) · 规划中**　可以只授权一家出版社分发一版配音，也可以允许制作工具在指定期限内用你的声音合成获准的书稿。适用的音视频通过数字水印关联来源凭证与授权证书，接收者可以分别核对成品来源、分发许可和本人审定记录。

### 开放接入，也保留离开的自由

鸣鸢可以独立使用。自有应用和第三方应用遵守同一套授权规则。以规划中的日程授权为例，个人助理只需得到你愿意分享的空闲时段，整本日历留在你手里。发出邀请，还需要你另行委托。

今天可以导出桌面工程，原件和成品需要另存。我们对独立迁移的要求是，断开鸣鸢以后，个人仍能在别的工具里找到每次更正的出处，团队仍能用原来的考题和判定标准检验新模型。

[数据与迁移](https://www.chimekite.com/about.html#rights)　·　[鸣鸢官网](https://www.chimekite.com/)　·　[support@chimekite.com](mailto:support@chimekite.com)

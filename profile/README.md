<a href="https://www.chimekite.com/"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/wind-small.png"><img src="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/wind.png" width="100%" alt="鸣鸢 ChimeKite · 一风起，万象生。水墨江面上，纸鸢的红线牵起声波与一帧帧画面。"></picture></a>

<p align="center"><a href="https://www.chimekite.com/platform.html"><strong>技术平台</strong></a>　·　<a href="https://www.chimekite.com/developers.html">开发文档</a>　·　<a href="https://www.chimekite.com/product.html">产品介绍</a></p>

## 让个人和企业真正拥有自己的 AI

**鸣鸢 ChimeKite 是一套可自主部署的多模态 AI 平台，提供桌面工作台、独立应用和可接入现有软件的作业接口。** 个人可以在自己的电脑上转写访谈、制作配音或编排短片。团队可以把推理、训练与评测部署在内网，接入已经在用的编辑器、知识库或业务系统。

模型服务会下线，应用也会换。一个人纠正过的记忆、一支团队多年积累的判断标准，应当独立于任何一家服务商长期保存。

**[鸣鸢始终站在数据持有者一边。](https://www.chimekite.com/about.html#principles)** 我们希望在你和各种 AI 服务之间守住一道边界。你决定哪些资料可以离开本机，哪些内容可以用于训练。应用只需要一段配音，就只交付音频，原声和模型仍由你保管。这份选择权，也包括带着自己的积累离开鸣鸢。

[作业示例](https://www.chimekite.com/developers.html#jobs)　·　[应用场景](https://www.chimekite.com/solutions.html)　·　[联系团队](mailto:support@chimekite.com)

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

## 从桌面工作台到已有软件

同一场采访，记者在[桌面工作台](https://www.chimekite.com/product.html#desktop)转写录音，剪辑师用独立的精校工具逐句回听、修订字幕。资料馆可以通过接口把获准公开的文字与时间位置接入自己的检索系统。原声留在馆内。

**桌面工作台 · 内测**　macOS · Windows · Linux 专机

[![通用场景 · 从检修记录中提取故障原因和处理办法](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-general.png)](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-general.png)

| [多模态创作](https://www.chimekite.com/product.html#character) | [模型训练](https://www.chimekite.com/product.html#training) |
| --- | --- |
| [![内容创作 · 离线编排文稿和分镜](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-creative.png)](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-creative.png) | [![训练中心 · 导入数据集和选择训练计划](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-train.png)](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-train.png) |
| 离线编排文稿和分镜，连接模型后按角色逐段配音。 | 导入样本，选择训练计划，跟踪进度，再用留出的样本检验效果。 |

### 专属智能 · 让配件搜索听懂顾客的话

[![家电厂售后人员在车间核对配件目录](https://www.chimekite.com/stories/factory.webp)](https://www.chimekite.com/solutions.html#choice)

“冰箱门上放牛奶的那一格裂了，能单买吗？”客服知道该查“冷藏室门瓶座”。搜索系统却把“制冰盒”排在前面。

团队把过往的咨询、确认适配的零件和容易混淆的零件整理成样本，用鸣鸢比较检索模型，找出值得专门训练的难题。评测时，换成训练里没出现过的问法。“冰箱侧门放酱油瓶的架子断了。”这次，正确的配件排到了哪里？

团队能用同一批问题对照新旧模型，检查哪些错配减少了，哪些原本能搜到的商品反而找不到了。换模型时，这套问题和判断标准依然有用。

[训练中心](https://www.chimekite.com/product.html#training)　·　[评测方法](https://www.chimekite.com/developers.html#evaluate)　·　[平台部署](https://www.chimekite.com/deployment.html)

### 多模态创作 · 把一句台词放回画面里

《江上来信》里，导演删掉了交代沈青身世的旁白。沈青看见信封上的落款，叫了一声“娘”。箫声停下，观众只听见船边的水声。工作台把对白、角色、分镜和配乐放进同一份工程。改一处台词，可以单独试听，再放回整场戏里比较。

[改写这一幕并导出分镜稿](https://www.chimekite.com/solutions.html#production)

## 数字记忆、数字分身与数字授权

<p align="center"><a href="https://www.chimekite.com/solutions.html#scenarios"><img width="49%" alt="外婆给家人讲起桥两边的老住户" src="https://www.chimekite.com/stories/pond.webp"></a> <a href="https://www.chimekite.com/solutions.html#identity"><img width="49%" alt="爷爷停下来，等孩子接故事的下一句。" src="https://www.chimekite.com/stories/voice.webp"></a></p>

**[数字记忆](https://www.chimekite.com/solutions.html#scenarios) · 规划中**　“我们家住在桥西。桥东那户，是你舅公家。”外婆的更正藏在一段旧录音里。写家史的人可以把不同应用里的笔记、对话和原声放在一起，保留本人确认的事实。换个写作工具，也能引用这条更正，找到原话。

**[数字分身](https://www.chimekite.com/solutions.html#identity) · 规划中**　“爷爷念到‘山上有座庙’，就该轮到我啦！”爷爷亲自挑出共读视频，教分身什么时候停下来等孩子接话。每个人都能持续更新自己的声音、形象、经历和表达习惯，决定分身能向谁讲哪些故事。经本人同意可为家人建立分身，也能为宠物记录独特的叫声和动作。

**[数字授权](https://www.chimekite.com/solutions.html#connections) · 规划中**　配音演员林岚同意为有声书补录一句。制作工具获准合成一次，只收回音频，原声和模型由她保管。发行许可限定书目、渠道和期限。适用的音视频通过数字水印关联来源凭证和授权证书，接收者可以分别核对谁生成、谁授权、本人是否审定。

### 开放接入，也保留离开的自由

鸣鸢可以独立使用。自有应用和第三方应用遵守同一套授权规则。按规划，设计公司可以只授权客户试绘三次，画稿和模型留在公司。客户若要把试绘稿印到商品上，还要另外取得许可。

今天可以导出桌面工程，原件和成品需要另存。我们对独立迁移的要求是，断开鸣鸢以后，个人仍能在别的工具里找到每次更正的出处，团队仍能用原来的考题和判定标准检验新模型。

[数据与迁移](https://www.chimekite.com/about.html#rights)　·　[鸣鸢官网](https://www.chimekite.com/)　·　[support@chimekite.com](mailto:support@chimekite.com)

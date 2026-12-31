<a href="https://www.chimekite.com/"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/wind-small.png"><img src="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/wind.png" width="100%" alt="鸣鸢 ChimeKite · 一风起，万象生。水墨江面上，纸鸢的红线牵起声波与一帧帧画面。"></picture></a>

<p align="center"><a href="https://www.chimekite.com/platform.html"><strong>技术平台</strong></a>　·　<a href="https://www.chimekite.com/developers.html">开发文档</a>　·　<a href="https://www.chimekite.com/deployment.html">接入与部署</a>　·　<a href="https://www.chimekite.com/product.html">桌面工作台</a>　·　<a href="https://www.chimekite.com/about.html">理念与承诺</a></p>

## 让个人和企业真正拥有自己的 AI

**鸣鸢 ChimeKite 是一套可自主部署的多模态 AI 基础设施，配有独立的桌面工作台。** 开发者用一套接口接入模型，管理推理、训练和评测。个人和团队打开工作台就能使用这些能力，无须为每个模型编写调用代码。

模型会更新，服务也会下线。一个人反复纠正过的记忆、一支团队多年积累的判断标准，应该比一代模型用得更久。

**[鸣鸢始终站在数据持有者一边。](https://www.chimekite.com/about.html#principles)** 你决定资料存在哪里，交给谁，能否用来训练。应用只需要一段朗读，就应该只收到那段音频，原始录音和声音模型可以留在你手里。这份选择权，也包括带着自己的积累离开鸣鸢。

## 技术平台

[![鸣鸢整体架构。应用接入、任务编排、多模态能力、资源调度、推理与训练、混合部署，贯穿资产管理和授权治理。](https://www.chimekite.com/platform/architecture.png)](https://www.chimekite.com/platform.html#architecture)

### 让应用独立于模型版本

应用提交任务，平台将模型、权重版本和运行引擎分别管理。切换兼容模型时，业务系统沿用原来的接口。一个流程可以组合多项任务，保留人工修订，单独重做需要更新的部分。

- **多模态推理**　文本生成、文本向量化、语音识别、语音合成、图像理解、图像生成、视频生成和音乐生成。可按任务配置 Native、vLLM 或 ComfyUI。
- **训练与评测**　通过插件接入训练框架，记录数据集、基础模型和配方的版本。将候选模型独立加载，与在用版本同题对照，再决定发布或回退。
- **算力与存储**　模型可以在本机、内网服务器或云端运行。训练时临时租用 GPU，断点、模型和评测结果写回自己的存储。
- **数据与授权**　检索、生成、训练分别授权。按使用者和用途核对素材许可，追踪任务使用的版本，撤回后阻止后续调用。

[十二个核心组件](https://www.chimekite.com/platform.html#components)　·　[模型接入](https://www.chimekite.com/developers.html#models)　·　[训练与评测](https://www.chimekite.com/platform.html#evaluation)　·　[授权与溯源](https://www.chimekite.com/platform.html#permissions)

### 把一项能力接入现有系统

以给书中的一段文字配音为例。阅读应用向已部署的鸣鸢网关提交这段文字和获准的音色，拿回音频，在原来的阅读器里播放。

1. 用 `GET /v1/capabilities` 查询当前账号可以使用的操作。
2. 用 `POST /v1/jobs` 提交 `tts.synthesize.v1` 作业，保存返回的 `job_id`。
3. 用 `GET /v1/jobs/{job_id}` 查询进度，完成后从 `output` 取回结果或文件编号。

[查看语音合成请求与返回值](https://www.chimekite.com/developers.html?operation=tts.synthesize.v1#jobs)　·　[网关部署](https://www.chimekite.com/developers.html#install)　·　[运行诊断](https://www.chimekite.com/developers.html#diagnose)

<a href="https://www.chimekite.com/deployment.html"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/deployments-small.png"><img src="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/deployments.png" width="100%" alt="自部署让企业资料留在内网。混合部署可按需租用 GPU 并将训练成果存回自有存储。云端托管适合随访问量扩容的在线服务。"></picture></a>

## 桌面工作台

**macOS · Windows · Linux 专机　｜　内测**

在[通用场景](https://www.chimekite.com/product.html#multimodal)里，选择已连接的本机或远程服务，提交文字、录音或图片。比如整理维修记录，可以先转写一段现场录音，再提取故障原因和处理方法。

[![通用场景 · 从检修记录中提取故障原因和处理办法](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-general.png)](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-general.png)

| [内容创作](https://www.chimekite.com/product.html#character) | [模型训练](https://www.chimekite.com/product.html#training) |
| --- | --- |
| [![内容创作 · 离线编排文稿和分镜](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-creative.png)](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-creative.png) | [![训练中心 · 导入数据集和选择训练计划](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-train.png)](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-train.png) |
| 离线编排文稿和分镜，连接模型后按角色逐段配音。 | 选择获准的训练计划，提交样本，跟踪进度并评测候选模型。 |

### 用自己的问题选模型

[![老周和同事在车间核对维修记录](https://www.chimekite.com/stories/factory.webp)](https://www.chimekite.com/solutions.html#choice)

维修组要换模型。老周挑出一张工单，上面写着“更换轴承后，异响**一度**消失”。

一个模型建议结单，另一个追问后来有没有复发。当天晚上，这台机器又报了修。对维修组来说，能不能读懂“一度”，比通用榜单上的名次更重要。

这就是鸣鸢想让团队一直保有的东西。工单是自己的，判断依据是自己的，下一次换模型，依然可以由自己出题。

[在工作台处理与生成内容](https://www.chimekite.com/product.html#desktop)　·　[训练中心](https://www.chimekite.com/product.html#training)　·　[资料与工程导出](https://www.chimekite.com/about.html#rights)

## 产品规划

<p align="center"><a href="https://www.chimekite.com/solutions.html#scenarios"><img width="49%" alt="外婆指着曾经的桂花塘，讲述学校的来历" src="https://www.chimekite.com/stories/pond.webp"></a> <a href="https://www.chimekite.com/solutions.html#identity"><img width="49%" alt="爷爷与孩子在窗边读故事书。第二本书的声音授权，由爷爷重新决定。" src="https://www.chimekite.com/stories/voice.webp"></a></p>

**[知识与记忆](https://www.chimekite.com/solutions.html#scenarios)**　外婆说的是“桂花塘”，转写稿却写成了“桂花堂”。这次改对了，换个模型还记得吗？把资料原件、出处、历次更正和本人确认的事实联系起来。你可以查看 AI 为什么这样理解你，纠正它，或者让它忘记。

**[数字分身](https://www.chimekite.com/solutions.html#identity)**　爷爷愿意用自己的声音给家人读一本书。换一本，还要再问他。持续维护自己的经历、声音、形象与表达习惯，经家人同意为他们建立档案，也能用照片、动作和叫声记录陪伴多年的宠物。使用声音、借用形象和代表本人表态分别许可。

**[应用授权](https://www.chimekite.com/solutions.html#connections)**　指定应用、用途、期限和返回范围。个人代理只需知道周五下午是否有空，整本日历留在你手里。发出邀请还需要你的同意。

**[成品核验](https://www.chimekite.com/platform.html#permissions)**　为交付物附上来源与授权证书，在适用的音视频中关联数字水印。接收者可以分别核对谁生成、谁许可、谁审定。

**[独立迁移](https://www.chimekite.com/about.html#rights)**　让知识、修订、工作方法和评测标准都能随你迁移。衡量鸣鸢是否做到了这一点，要看离开以后，你能否在另一套工具里继续工作。

[鸣鸢官网](https://www.chimekite.com/)　·　[support@chimekite.com](mailto:support@chimekite.com)

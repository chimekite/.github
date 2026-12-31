<a href="https://www.chimekite.com/"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/wind-small.png"><img src="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/wind.png" width="100%" alt="鸣鸢 ChimeKite · 一风起，万象生。让个人和企业真正拥有自己的 AI。"></picture></a>

<p align="center">
  <a href="https://www.chimekite.com/"><strong>鸣鸢官网</strong></a>　·　
  <a href="#产品形态与客户端获取"><strong>获取客户端</strong></a>　·　
  <a href="https://www.chimekite.com/platform.html">技术架构</a>　·　
  <a href="https://www.chimekite.com/solutions.html">应用场景</a>　·　
  <a href="https://www.chimekite.com/developers.html">开发文档</a>　·　
  <a href="https://www.chimekite.com/changelog.html">更新日志</a>
</p>

## 让个人和企业真正拥有自己的 AI

**鸣鸢 ChimeKite 是一套面向个人与企业的自有 AI 内核与桌面端产品。** 底层是可自主部署、跨模型解耦的**鸣鸢内核（ChimeKite Core `v1.0.2`）**，上层是开箱即用的**鸣鸢桌面端（ChimeKite Desktop `v1.0-beta.7` · Core `1.0.2`）**与独立场景应用。

模型每季度换代，云端服务也会下线。一个人反复修正过的记忆、一支团队多年沉淀的业务标准，不该被锁死在任何一家模型厂商的黑盒里。

**[鸣鸢始终站在数据持有者一边。](https://www.chimekite.com/about.html#principles)** 你的资料、声音、形象与专属模型留存在自己手里；对外开放能力时只交成品、不交原件，全程可溯可鉴真；即使有一天离开鸣鸢，全部积累依然可以完整带走。

---

## 核心基座能力

鸣鸢采用六层解耦架构，将**应用入口、模型引擎、算力节点与资产主库**彻底分离，并用印信权限内核贯穿每一次读写与调用。

[![鸣鸢六层产品架构图：应用入口、任务编排、多模态能力、算力调度、推理与训练、混合部署，贯穿资产与授权治理。](https://www.chimekite.com/platform/architecture.png)](https://www.chimekite.com/platform.html#architecture)

| 核心能力 | 解决什么问题 |
| --- | --- |
| [**全模态一体**](https://www.chimekite.com/product.html#desktop) | 一套协议统一调度**文本、向量、转写、语音、视觉理解、图像、视频与音乐**八类能力。同一工程内协同编排，长任务断电可续跑，改一句台词只重做这一句。 |
| [**模型自由**](https://www.chimekite.com/platform.html#inference) | 屏蔽 Native、vLLM、ComfyUI 与多类训练框架的工程门槛。用自有历史合同、工单或定稿直接对比并微调专属模型，旧模型停服时验证无退步再一键切换。 |
| [**数据防火墙**](https://www.chimekite.com/platform.html#permissions) | 原始素材、长期记忆与特征模型永不出库。对外调用遵循 **生成水印 → 受控授权 → 链式溯源 → 平台鉴伪** 四步闭环，按用途次数放行，撤权即停。 |
| [**生态连接**](https://www.chimekite.com/product.html#open) | 桌面工作台、独立应用、个人助理与企业既有系统共用同一套协议。底层自由更换模型与算力，上层业务代码无需重写。 |

### 算力与数据按需组合

服务部署在哪、算力跑在哪、资料存在哪三者解耦，从个人电脑、NAS 到企业集群平滑演进：

<a href="https://www.chimekite.com/platform.html#deployment"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/deployments-small.png"><img src="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/deployments.png" width="100%" alt="自主部署、混合部署与云端托管三种方式按需组合。"></picture></a>

- **自主部署**：原件与模型留在个人电脑、NAS 或企业内网，自有显卡全程本地运行。
- **混合部署**：日常低成本本地推理，集中微调时按需租用临时 GPU，训练成果写回自有主库并自动清盘。
- **云端托管**：零运维弹性扩缩，指定存储区域与留存期，随时可迁回本地。

> 需要对接网关、查看八类多模态接口或自部署指南？请前往独立 **[开发文档](https://www.chimekite.com/developers.html)** 或查看 **[十二模块协作架构](https://www.chimekite.com/platform.html#components)**。

---

## 产品形态与客户端获取

在统一基座之上，鸣鸢提供三种开箱即用的交付形态——无需编写调用代码，打开即可在自己的设备上使用：

1. **鸣鸢桌面工作台**：集通用多模态处理、内容创作、模型微调对比与算力管理于一体的主客户端，私密材料本机直出。
2. **独立场景应用**：如本机智能转写与出版精校等轻量单场景工具，专注单一环节、与工作台主库无缝互通。
3. **既有系统接入**：将鸣鸢能力以标准受控接口嵌入企业现有的文档、创作、知识库或业务流程中。

[![鸣鸢桌面工作台 · 通用场景：本机已连接状态下的合同条款核对与红线比对](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-general.png)](https://www.chimekite.com/product.html#desktop)

| [专属模型定制与对比](https://www.chimekite.com/product.html#training) | [全模态内容创作](https://www.chimekite.com/solutions.html#production) |
| --- | --- |
| [![训练中心 · 200 份历史审单验证与新旧模型对比](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-train.png)](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-train.png) | [![内容创作 · 角色配音局部重做与水印授权凭证](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-creative.png)](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-creative.png) |
| 用自有脱敏样本微调专属能力，一屏对照准确率与错例，确认无退步再发布。 | 文稿、角色音色、分镜与配乐同工程编排，单句重做并绑定数字水印与授权凭证。 |

### 客户端下载与版本状态

鸣鸢采用**鸣鸢桌面端（ChimeKite Desktop）**与**鸣鸢内核（ChimeKite Core）**双轨演进，主版本号统一对齐 `v1.0`。桌面端目前处于持续迭代内测阶段，正式公开版发布后将同步上线 GitHub Releases 与官网客户端入口：

| 产品线 | 适用平台与形态 | 当前版本 | 获取与说明 |
| --- | --- | --- | --- |
| **鸣鸢桌面端 · macOS** | Apple Silicon / Intel | `v1.0-beta.7` · Core `1.0.2` | 本机优先运行，可随时挂载远程算力节点 · [官网客户端入口](https://www.chimekite.com/) |
| **鸣鸢桌面端 · Windows** | Windows 10 / 11（本地 GPU） | `v1.0-beta.7` · Core `1.0.2` | 完整工作台能力与本地显卡加速 · [官网客户端入口](https://www.chimekite.com/) |
| **鸣鸢桌面端 · Linux 专机** | Ubuntu / 离线专机包 | `v1.0-beta.7` · Core `1.0.2` | 原生离线安装包、长任务一键取消与离线迁移恢复 · [查看变更](https://www.chimekite.com/changelog.html) |
| **鸣鸢内核（ChimeKite Core）** | 自部署 / 混合 / 托管网关 | `v1.0.2` | 本地八类多模态能力、分段授权校验与断点续跑 · [部署与开发文档](https://www.chimekite.com/developers.html#install) |

- **申请体验与企业交付**：如需获取最新内测安装包、Linux 专机离线包或安排内网部署验证，请发邮件至 [support@chimekite.com](mailto:support@chimekite.com)（注明操作系统与使用场景）。
- **版本更新追踪**：查看 **[双轨更新日志](https://www.chimekite.com/changelog.html)**，了解桌面端体验与基座内核的每一期真实改动。

---

## 五大真实场景

<p align="center">
  <a href="https://www.chimekite.com/solutions.html#scenarios"><img width="49%" alt="数字记忆：打破黑盒绑定，记忆归己掌控" src="https://www.chimekite.com/stories/memory.jpg"></a>
  <a href="https://www.chimekite.com/solutions.html#identity"><img width="49%" alt="数字分身：不止克隆皮囊，持续生长的分身" src="https://www.chimekite.com/stories/twin.jpg"></a>
</p>
<p align="center">
  <a href="https://www.chimekite.com/solutions.html#choice"><img width="49%" alt="专属智能：屏蔽框架门槛，打造专属模型" src="https://www.chimekite.com/stories/eval.jpg"></a>
  <a href="https://www.chimekite.com/solutions.html#connections"><img width="49%" alt="数字授权：生成水印、受控授权、链式溯源与平台鉴伪" src="https://www.chimekite.com/stories/auth.jpg"></a>
</p>

- **[数字记忆](https://www.chimekite.com/solutions.html#scenarios)** `规划中` — 打破主流 AI 的黑盒绑定，把偏好、文档与会议录音收归自有主库；AI 推测与本人确认分开留档、白盒可查，切换任何工具都能直接沿用。
- **[数字分身](https://www.chimekite.com/solutions.html#identity)** `规划中` — 把经历、声线、形象与表达习惯融合成持续生长的数字身份；经本人同意也能留住家人讲故事的节奏与宠物的影像叫声，权责清晰防冒用。
- **[专属智能](https://www.chimekite.com/solutions.html#choice)** — 抹平推理与训练的工程门槛，用历史合同、工单或定稿直接微调并对比新旧模型，模型换代停服时平滑切换、不满意随时回退。
- **[多模态创作](https://www.chimekite.com/solutions.html#production)** — 写稿、转写、配音、分镜与配乐放进同一份工程；角色声线与形象跨镜一致，单句局部重做不破坏整场节奏，交付自带精校与授权凭证。
- **[数字授权](https://www.chimekite.com/solutions.html#connections)** `规划中` — 原件与特征模型永不出库；通过 **生成水印 → 受控授权 → 链式溯源 → 平台鉴伪** 四步闭环，让外部平台免账号即可核验真伪，并支持随时撤权。

---

## 理念与离开的自由

> **一个人不该因为 AI 越来越懂自己，就越来越难以离开它。**

鸣鸢取自南通板鹞——风在变，线始终握在你手里。无论你使用鸣鸢桌面工作台，还是通过开放接口连接第三方应用，我们的 [**六项承诺**](https://www.chimekite.com/about.html#principles) 同样生效：记住的随时能改、授权的只做这一件事、声音形象由本人做主、基础导出与水印核验不设付费门槛。

衡量一套系统是否真正把数据归还给你，就看你决定离开时有多轻松——你的文稿、修订记录、验证样本与授权凭证都可以随时带走，换个工具依然可读可用。

<p align="center">
  <a href="https://www.chimekite.com/">鸣鸢官网</a>　·　
  <a href="https://www.chimekite.com/developers.html">开发文档</a>　·　
  <a href="https://www.chimekite.com/changelog.html">更新日志</a>　·　
  <a href="https://www.chimekite.com/about.html#rights">离开的自由</a>　·　
  <a href="mailto:support@chimekite.com">support@chimekite.com</a>
</p>

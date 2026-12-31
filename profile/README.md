<a href="https://www.chimekite.com/"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/wind-small.png"><img src="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/wind.png" width="100%" alt="鸣鸢 ChimeKite · 一风起，万象生。水墨江面上，纸鸢的红线牵起声波与一帧帧画面。"></picture></a>

<p align="center">
  <a href="https://www.chimekite.com/"><strong>鸣鸢官网</strong></a> · <a href="https://www.chimekite.com/about.html#architecture">产品架构</a> · <a href="https://www.chimekite.com/developers.html">开发文档</a> · <a href="https://www.chimekite.com/deployment.html">部署方案</a>
</p>

**鸣鸢 ChimeKite** 提供多模态 AI 基础设施与行业解决方案。你可以从桌面客户端发起推理和训练任务，也可以通过 API 把模型接入自己的应用。企业可以独立部署整套方案，或把检索、转写和审校等功能嵌入已有系统。

## 桌面客户端

[鸣鸢桌面工作台](https://www.chimekite.com/product.html#desktop) 支持连接本机或远程模型。macOS、Windows 和 Linux 均在**内测**。

打开工作台，默认进入[通用场景](https://www.chimekite.com/product.html#multimodal)。比如整理检修记录，可以先把录音转成文字，再提取故障原因和处理办法。

[![通用场景 · 从检修记录中提取故障原因和处理办法](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-general.png)](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-general.png)

| [内容创作](https://www.chimekite.com/product.html#character) | [模型训练](https://www.chimekite.com/product.html#training) |
| --- | --- |
| [![内容创作 · 离线编排文稿和分镜](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-creative.png)](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-creative.png) | [![训练中心 · 导入数据集和选择训练计划](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-train.png)](https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/workbench-train.png) |
| 离线编排文稿和分镜，连接模型后按角色逐段配音。 | 选择获准的训练计划，提交样本，跟踪进度并评测候选模型。 |

以上为客户端离线预览，点击图片可查看原图。可用模型和训练计划取决于所连接的环境与账号权限。

## 场景规划

| 场景 | 进展 | 可以做什么 |
| --- | --- | --- |
| [智能转写与出版精校](https://www.chimekite.com/solutions.html#transcription) | 本机可用 | 回听原声，校对专名，导出正文和字幕。 |
| [有声内容制作](https://www.chimekite.com/solutions.html#production) | 分段配音可用 | 按角色逐段配音，试听并合成音频。 |
| [企业知识库与问答](https://www.chimekite.com/solutions.html#knowledge) | 规划中 | 检索手册、图表和录音，回答附原始出处。 |
| [课程与培训](https://www.chimekite.com/solutions.html#learning) | 规划中 | 从审定的讲义制作分级课程和讲解音频。 |
| [品牌与商品内容](https://www.chimekite.com/solutions.html#brand) | 规划中 | 从一套商品资料制作多渠道文案、主图与短片。 |
| [企业模型定制](https://www.chimekite.com/solutions.html#custom) | 规划中 | 用审定的工单训练分类模型，核对错分和漏判。 |
| [影视译制与视频生产](https://www.chimekite.com/solutions.html#video) | 规划中 | 多语言本地化、数字人口播与批量视频。 |
| [专属声音与角色管理](https://www.chimekite.com/solutions.html#voices) | 规划中 | 跨项目选用音色、形象与动作，核对版本和授权。 |

## 开发者接入

八类推理任务共用一套作业接口，涵盖文本生成、文本向量化、语音识别、语音合成、图像理解、图像生成、视频生成和音乐生成。

先用 `GET /v1/capabilities` 查询当前账号可用的操作，再通过 `POST /v1/jobs` 提交任务。凭返回的 `job_id` 调用 `GET /v1/jobs/{job_id}`，作业成功后从 `output` 读取结果或文件编号。

[作业示例](https://www.chimekite.com/developers.html#jobs) · [接入模型](https://www.chimekite.com/developers.html#models) · [模型训练](https://www.chimekite.com/product.html#training) · [评测方法](https://www.chimekite.com/developers.html#evaluate)

## 部署与资产管理

[模型、算力和存储可以分别选择。](https://www.chimekite.com/product.html#library) 训练时可以临时租用 GPU，只将获准使用的样本送去计算。释放 GPU 后，数据和模型仍保存在自己的存储里。

<a href="https://www.chimekite.com/deployment.html"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/deployments-small.png"><img src="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/deployments.png" width="100%" alt="自部署让企业资料留在内网。混合部署可按需租用 GPU 并将训练成果存回自有存储。云端托管适合随访问量扩容的在线服务。"></picture></a>

联系邮箱　[support@chimekite.com](mailto:support@chimekite.com)

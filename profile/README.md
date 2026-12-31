<a href="https://www.chimekite.com/"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/wind-small.png"><img src="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/wind.png" width="100%" alt="鸣鸢 ChimeKite · 一风起，万象生。水墨江面上，纸鸢的红线牵起声波与一帧帧画面。"></picture></a>

<p align="center">
  <a href="https://www.chimekite.com/"><strong>鸣鸢官网</strong></a> · <a href="https://www.chimekite.com/about.html#architecture">产品架构</a> · <a href="https://www.chimekite.com/developers.html">开发文档</a> · <a href="https://www.chimekite.com/deployment.html">部署方案</a>
</p>

**鸣鸢 ChimeKite** 提供多模态 AI 基础设施与行业解决方案。你可以从桌面客户端发起推理和训练任务，也可以通过 API 把模型接入自己的应用。企业可以独立部署整套方案，或把检索、转写和审校等功能嵌入已有系统。

## 桌面客户端

鸣鸢桌面工作台启动后默认进入 **通用场景**。从左上角切换到 **内容创作**，已有的工程、素材引用和任务记录会保留。

- **通用场景**　从一项任务开始。上传录音转成文字，读懂图表，或把文本转成可供检索的向量。也可以在训练中心选择已授权的训练计划，提交后在任务中心查看进度。
- **内容创作**　按项目整理文稿、角色、分镜与配乐。可以先离线写稿、编排片段，连接模型后再逐段配音、生成画面和视频。

桌面工作台面向 macOS 和 Windows，另有 Linux 专机客户端。目前仅限授权试用。可用的模型和训练计划取决于所连接的环境与账号权限。

## 开发者接入

八类推理任务共用一套作业接口，涵盖文本生成、文本向量化、语音识别、语音合成、图像理解、图像生成、视频生成和音乐生成。

先用 `GET /v1/capabilities` 查询当前账号可用的操作，再通过 `POST /v1/jobs` 提交任务。凭返回的 `job_id` 调用 `GET /v1/jobs/{job_id}`，作业成功后从 `output` 读取结果或文件编号。

[作业示例](https://www.chimekite.com/developers.html#jobs) · [接入模型](https://www.chimekite.com/developers.html#models) · [统一训练](https://www.chimekite.com/product.html#training) · [评测方法](https://www.chimekite.com/developers.html#evaluate)

## 行业应用与部署

**模型、算力和存储可以分别选择。** 训练时可以临时租用 GPU，只将获准使用的样本送去计算。释放 GPU 后，数据和模型仍保存在自己的存储里。

<a href="https://www.chimekite.com/deployment.html"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/deployments-small.png"><img src="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/deployments.png" width="100%" alt="自部署让企业资料留在内网。混合部署可按需租用 GPU 并将训练成果存回自有存储。云端托管适合随访问量扩容的在线服务。"></picture></a>

[企业知识库](https://www.chimekite.com/solutions.html#knowledge) · [智能转写](https://www.chimekite.com/solutions.html#transcription) · [教育培训](https://www.chimekite.com/solutions.html#learning) · [品牌内容](https://www.chimekite.com/solutions.html#brand) · [有声制作](https://www.chimekite.com/solutions.html#production)

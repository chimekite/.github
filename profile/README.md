<a href="https://www.chimekite.com/"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/wind-small.png"><img src="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/wind.png" width="100%" alt="鸣鸢 ChimeKite · 一风起，万象生。水墨江面上，纸鸢的红线牵起声波与一帧帧画面。"></picture></a>

<p align="center">
  <a href="https://www.chimekite.com/"><strong>鸣鸢官网</strong></a> · <a href="https://www.chimekite.com/product.html">产品</a> · <a href="https://www.chimekite.com/developers.html">开发文档</a> · <a href="https://www.chimekite.com/deployment.html">部署方案</a>
</p>

**鸣鸢 ChimeKite** 把转写、配音和影像制作放在同一套创作工具里。创作团队可以逐句打磨对白，开发者可以把这些能力接入自己的工作流，选择模型在哪里运行、素材留在哪里。

## 《江上来信》里的十六秒

渡口，沈青接过一封信。她说「这封信，我替你送。」如果想让听众知道她急着赶路，试试把这句改成「天黑之前，我一定送到。」

<a href="https://www.chimekite.com/solutions.html#production"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/letter-small.png"><img src="https://raw.githubusercontent.com/chimekite/.github/main/profile/assets/letter.png" width="100%" alt="《江上来信》第三章「渡口」分轨示意。沈青手执书信，第二句对白和对应的声轨用朱红色标出，旁白与江水声各自独立。"></picture></a>

[打开有声制作示例](https://www.chimekite.com/solutions.html#production)，点选红色声轨，改写沈青的台词并导出新稿。重配时只需替换这一句，前后的旁白和贯穿全段的江水声都可以保留。

## 用 API 给这句台词配音

把 `script_asset` 和 `voice_asset` 换成已授权的台词和音色素材 ID，再用 `POST /v1/jobs` 提交给本地作业网关。

```json
{
  "operation": "tts.synthesize.v1",
  "route": { "execution": "local" },
  "input": {
    "text_id": "script_asset",
    "voice_id": "voice_asset",
    "language": "zh",
    "format": "wav"
  }
}
```

用返回的 `job_id` 查询进度。作业成功后，通过 `output.audio_id` 下载这句对白的 WAV 文件。

[作业接口](https://www.chimekite.com/developers.html#jobs) · [选择模型](https://www.chimekite.com/developers.html#models) · [本地部署](https://www.chimekite.com/developers.html#install)

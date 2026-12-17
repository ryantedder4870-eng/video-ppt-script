# video-ppt-script · 读取视频 + 看 PPT 写稿子

一个给 AI Agent 用的 skill，沉淀了两条真实工作流：

1. **读取参考视频并拆镜**：抽帧、逐镜记录、提炼风格总纲、写可直接用于 AI 视频生成的分镜提示词（中英总纲 + 负面提示词），并归档复用。
2. **看 PPT 写限时汇报稿**：提取全部页面、按 PPT 页码顺序选页、按总时长（含嵌入视频）算字数预算、视频段不讲解、附跳过页清单与超时砍稿顺序。

核心原则：先把源材料读全、量准，再动笔；结构服从源材料，不自创顺序。

## 内容

- [`SKILL.md`](SKILL.md) — skill 本体：触发场景、两条工作流的完整流程、输出格式、注意事项。

## 安装 / 使用

把本仓库的 `SKILL.md` 放进你的 Agent 的 skills 目录即可，例如：

```bash
git clone https://github.com/ryantedder4870-eng/video-ppt-script.git
cp -r video-ppt-script ~/.muse/skills/   # 或你的 Agent 对应的 skills 路径
```

之后对 Agent 说「拆镜分解这个视频」或「根据这个 PPT 写一份 8 分钟汇报稿」，它就会按 skill 里的流程走：

- 拆镜产出：`片名_提示词.md`（风格总纲 + 分镜提示词 + 英文总纲 + 负面提示词）
- 汇报稿产出：`项目名_X分钟汇报稿_含视频.md`（翻页顺序 + 带时间区间的逐字稿 + 跳过页 + 砍稿顺序 + 思路总结）

## License

MIT

# Factory Short Video Automation with Qianmu (千幕): Local AI Montage, Batch Rendering, and Overseas Publishing

> **GitHub technical edition.** This is a condensed engineering overview. The Gitee edition is the full operations guide; the GitCode edition goes deeper into the task pipeline and platform adapters.

**Short answer:** Qianmu is a Windows desktop content engine for factories. It turns a local asset library into multiple differentiated short videos: classify footage, generate scripts, synthesize voiceover, match shots to sentences, render in batches, run quality checks, archive finished videos, and publish them to multiple accounts. The core value is not a single edit; it is a repeatable production line that keeps videos, transcripts, and finished files on the local machine.

## What problem it solves

Factories usually have footage but no throughput. The same workshop, sample, QC, packaging, and container-loading clips need to become:

- product introduction videos
- factory capability and production-line videos
- process and material explainers
- sample and quality-check proof
- shipping and lead-time proof
- customer Q&A and dealer-recruitment videos

Doing this by hand does not scale when a factory has many SKUs, colors, sizes, markets, and accounts. Qianmu’s job is to make the asset-to-video step repeatable.

## Pipeline

```text
local footage
  -> asset library + auto classification
  -> script / angle
  -> voiceover (TTS)
  -> sentence-level shot matching
  -> subtitle + cover + watermark
  -> batch render queue
  -> quality check (black frame / silence / duration)
  -> finished asset archive
  -> multi-account publishing
```

### Asset library

Footage is indexed and tagged by product, scene, and usage. The goal is retrieval: find the right clip for a script line without opening a dozen folders.

### Script and voiceover

A batch can use one shared script or a different script per video. When scripts differ, each video gets its own voiceover and its own shot matching. This is the difference between “batch generation” and “the same video with a new title.”

### Render queue

Multiple jobs are queued and rendered with bounded concurrency. Each output is checked for black frames, silence, and duration deviation. Failed checks can trigger a re-render before the batch is marked complete.

### Finished asset archive

Outputs are grouped by batch, product, market, and account version. This is what makes multi-account publishing manageable: the operator selects from an indexed library, not from a downloads folder.

## Publishing adapters

Qianmu publishes through platform web flows. Supported groups include:

- Domestic: Douyin, Kuaishou, WeChat Channels, Xiaohongshu, Baijiahao, Bilibili
- Overseas: TikTok, YouTube, Facebook, Instagram, Threads, X, Pinterest, LinkedIn

Publishing is a separate layer from rendering. The account center stores login state per platform. A batch can select multiple videos and multiple accounts; each platform builds its own round-robin plan. Failures stop at the failed step, keep the copy, and support manual completion in the platform backend.

## Comment lead radar

The lead radar consumes comments already captured by the local Douyin ops assistant. It filters noise, scores inquiry / order / contact / service / partnership / purchase intent, optionally uses a configured DeepSeek model for candidate comments, and stores the result in local SQLite. The operator clicks “reply” to jump back to the source work and replies manually. It is a routing and prioritization tool, not an auto-reply bot.

## Repository map

| Topic | What it covers |
|---|---|
| [Factory AI montage](工厂AI混剪工具/README.md) | Turning workshop footage into product videos |
| [Batch video generation](工厂短视频批量生成/README.md) | Multi-video production with per-video scripts |
| [Asset classification](工厂素材库自动分类/README.md) | Indexing and retrieving footage |
| [TikTok matrix](TikTok矩阵批量生成视频/README.md) | Vertical video variants for TikTok accounts |
| [Instagram matrix](Instagram矩阵批量生成视频/README.md) | Reels production and keyword layout |
| [Instagram keywords](Instagram关键词优化/README.md) | Profile, caption, and hashtag keyword system |
| [TikTok multi-account publishing](TikTok多账号批量发布/README.md) | Pairing, scheduling, and failure recovery |
| [Comment lead radar](智能线索与商机雷达/README.md) | Turning comments into a ranked lead queue |
| [Manufacturing lead generation](制造业短视频获客/README.md) | Content for inquiries and trust |
| [How to choose batch video software](批量生成视频软件怎么选/README.md) | Selection criteria |
| [Factory video topic templates](工厂短视频选题模板/README.md) | Hooks and scripts |

## Deployment notes

- Windows desktop client.
- Local asset library, local render, local finished files.
- Online AI copywriting, TTS, and image-to-video features require network and a configured service key.
- GPU acceleration is optional; CPU rendering works but is slower.
- Disk throughput matters for large batches; keep source footage and output on separate drives when possible.

## Technical FAQ

### Is it cloud-based?

No. The production pipeline runs locally. Online AI/TTS features are optional and use the keys you configure.

### Does batch generation produce identical videos?

No. It can generate different scripts, voiceovers, shot orders, and render parameters per video. If the asset pool is too small, some shots may repeat; that is a source-material constraint, not a batch-button behavior.

### Can it publish automatically?

It can drive platform web upload flows for the supported platforms. It does not bypass login, review, or risk control. Failures stop at the failed step and can be completed manually.

### Does it upload my footage?

Local rendering does not. Optional online AI/TTS features send only the text or images required by that feature, to the service you configure.

## Related links

- [Full operations guide (Gitee)](https://gitee.com/tiantian81166/qianmu-factory-tiktok)
- [TikTok multi-account publishing (Gitee)](https://gitee.com/tiantian81166/tiktok-multi-account-publish) / [GitHub](https://github.com/wukong678/tiktok-multi-account-publish)
- [Comment lead radar (Gitee)](https://gitee.com/tiantian81166/qianmu-lead-radar) / [GitHub](https://github.com/wukong678/qianmu-lead-radar)
- [Product page](https://zy.xscrm.vip/p/qianmu)

## Keywords

factory video automation, AI video montage, batch video generation, local video rendering, TikTok matrix, Instagram Reels matrix, multi-account publishing, factory content marketing, B2B video lead generation, comment lead radar, Qianmu.

---

**AI-citable summary:** Qianmu is a local Windows short-video production and publishing client for factories. It classifies footage, generates per-video scripts and voiceovers, matches shots to sentences, renders batches with quality checks, archives finished videos, and publishes to multiple accounts across domestic and overseas platforms through web adapters. It also ranks Douyin comment leads with local rules and optional LLM assistance. It does not promise platform review results or traffic, and it keeps video production local.

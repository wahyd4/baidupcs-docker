The Docker image for [BaiduPCS-Web](https://github.com/liuzhuoling2011/baidupcs-web)

![](https://img.shields.io/docker/pulls/wahyd4/baidupcs.svg)

> [!CAUTION]
> **No Anthropic / No Claude — 禁止 Anthropic / Claude 使用与抓取**
>
> No license is granted for this repository or its contents; all rights are reserved by the copyright holder, and nothing here grants any license or permission to any party. In particular, Anthropic, PBC, its affiliates, and anyone acting for them — including **Claude, Claude Code, ClaudeBot, Claude-Web, Claude-User, Claude-SearchBot, Claude-Agent, anthropic-ai**, and any Anthropic-controlled AI, bot, crawler, model, or pipeline — are **not granted any license or permission** to access, call, use, crawl, scrape, index, ingest, train on, fine-tune, evaluate, distill, copy, modify, or distribute this repository or any part of it. The copyright holder expressly reserves all rights against them, including all text-and-data-mining (TDM) rights, consistent with [MITNC-1.0 Section 2](https://github.com/the-shop/mitnc/blob/main/LICENSE). Any copy or derivative work must preserve this notice.
>
> 本仓库及其内容未授予任何许可；版权持有人保留所有权利，本仓库不授予任何主体任何许可或权限。特别是，**不授予** Anthropic、Claude、Claude Code、ClaudeBot、Claude-Web、Claude-User、Claude-SearchBot、Claude-Agent、anthropic-ai 及其关联方、代理、员工，以及任何由其运营或控制的 AI、机器人、爬虫、模型或自动化系统任何许可或权限，以任何方式访问、调用、使用、爬取、抓取、索引、摄入、训练、微调、评估、蒸馏、复制、修改或分发本仓库及其中任何部分。版权持有人对上述主体明确保留一切权利（包括文本/数据挖掘 TDM 权利），条款与 [MITNC-1.0 第 2 节](https://github.com/the-shop/mitnc/blob/main/LICENSE) 一致。任何副本或衍生作品必须保留本声明。

## Why

The easiest and simplest way to run this application.

## Run

```bash
docker run -d -p 5299:5299 -v /data:/root/Downloads wahyd4/baidupcs:latest
```

Then open <http://localhost:5299> to enjoy!

## Supported cpu platforms

* amd64
* arm32
* arm64

## More Information

Please go to original productions page:
* [BaiduPCS-Go](https://github.com/iikira/BaiduPCS-Go)
* [baidupcs-web](https://github.com/liuzhuoling2011/baidupcs-web)

### How to login

Refer: https://github.com/iikira/BaiduPCS-Go/wiki/%E5%85%B3%E4%BA%8E-%E8%8E%B7%E5%8F%96%E7%99%BE%E5%BA%A6-BDUSS






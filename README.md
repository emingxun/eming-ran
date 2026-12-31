# 雪聊 / Snowchat

本地优先的 Windows AI 角色扮演聊天客户端框架源码。当前源码快照版本：`0.10.20`。

> **注意：本仓库只提供客户端框架源码，不是开箱即用的成品，也不是一键安装包。**
>
> 使用前需要自己准备 Node.js 环境、模型接口、角色卡、皮套和插件。只想直接打开就玩的话，这个仓库不适合你。

## 起源

最初只是想和喜欢的人多有一点话题。

那时候我们在 QQ 上玩智能体，后来 QQ 把框架协议封了，玩不了了。我想，要不干脆自己搭一个能聊天的地方，替代 QQ，接着聊下去。

于是就开始搓。一路搓到现在，变成了雪聊。

说白了，起因挺莫名其妙的：只是想把那个话题续下去。

## 功能

- 角色卡式 AI 聊天：角色卡、会话、消息编辑 / 重发 / 撤回 / 复制、跨会话草稿
- 本地 SQLite 存储：聊天记录、长期记忆、总结记忆方案
- OpenAI 兼容模型接口：可接自己的 API、本地 Ollama 或外部本地网关
- 本地模型管理：Ollama 启停、内存占用、云端 / 本地模型切换
- 语音朗读：对接外部 Qwen TTS HTTP 服务
- 屏幕感知与视觉输入
- 手机端配对页面、桌面皮套窗口、外部插件系统

## 快速开始

要求：Windows 10 / 11，Node.js `>= 22.13.0`，npm。

```bash
npm install
npm run check
npm start
```

首次启动后，进入“设置 → 模型配置”填写自己的 OpenAI 兼容接口。仓库不内置模型网关，默认地址 `http://127.0.0.1:28326` 只是给外部本地网关预留的。

如果 `better-sqlite3` 报 ABI 不匹配：

```bash
npx @electron/rebuild -f -w better-sqlite3
npm start
```

## 不包含什么

以下内容不会进入仓库：

- 角色卡、聊天记录、记忆库、个人配置、日志、密钥
- OFM 网关源码、副本、压缩包和 Node 运行时
- Live2D / Inochi2D / mesh 皮套运行时与模型、第三方舞台素材
- 第三方插件与 `node_modules`

皮套、角色卡和插件均由使用者自行提供。详细边界见 [docs/THIRD_PARTY_ASSETS.md](docs/THIRD_PARTY_ASSETS.md)。

## 许可

> **许可：PolyForm Noncommercial 1.0.0 + 单独商业授权**
>
> 本项目是 source-available，不是 OSI 定义的开源软件。个人与非商业用途可以免费使用；任何商业用途必须事先取得作者书面授权。

- 个人、非商业用途：按 [LICENSE](LICENSE) 免费使用
- 商业、闭源商用、SaaS、转售等：必须事先取得作者书面授权，见 [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md)
- 联系作者：GitHub [@emingxun](https://github.com/emingxun)；商业授权询问可以开一个标题为 `Commercial License Inquiry` 的 Issue，不要贴敏感信息

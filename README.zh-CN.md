# 你好，我是陈科坤 👋

独立研究者，做**多模态表征**、**稀疏 MoE 推理服务**与**去中心化设备协同**方向的参考实现。

[![Repositories](https://img.shields.io/badge/repositories-4-256991?style=flat-square)](https://github.com/chenkekun?tab=repositories)
[![License](https://img.shields.io/badge/license-Research-256991?style=flat-square)](https://github.com/chenkekun/OmniRep/blob/main/LICENSE)
[![Verified](https://img.shields.io/badge/claims-CI--verified-2ea44f?style=flat-square)](https://github.com/chenkekun/OmniRep/actions)

[English](README.md) | **简体中文**

---

## 方向

- **多模态表征**——文本、图像、视频、音频、传感器流与控制信号共享同一个离散 token 空间。
- **稀疏 MoE 推理服务**——调度、前缀缓存、Prefill/Decode 解耦。
- **去中心化协同**——稳定设备身份、公网感知的存活判断、按速度加权的多路传输。
- **可复现方法**——每个公布的数字都由仓库内脚本产出并由 CI 断言。

---

## 项目

### [OmniRep](https://github.com/chenkekun/OmniRep) · [English](https://github.com/chenkekun/OmniRep/blob/main/README.md)

面向长序列多模态高效建模的统一离散表征架构。文本、图像、视频、音频、传感器流与控制信号共享同一个 token 空间并对称编解码。流式等价性、稀疏路由、记忆衰减、共享码本与确定性往返等数值性质仅用 NumPy 即可验证，并由 CI 断言。

`Python` · `NumPy` · `多模态` · `稀疏 MoE` · `状态空间`

### [moe-serving-sim](https://github.com/chenkekun/moe-serving-sim) · [English](https://github.com/chenkekun/moe-serving-sim/blob/main/README.md)

纯 Python 的 MoE 推理服务模拟器：缓存感知路由、分层预填充、增量专家传输、推测稀疏预填充与 PD 解耦。每项技术都是可配置开关，消融矩阵把每项收益归因到对应机制。

`Python` · `推理服务` · `调度` · `消融`

### [multipath-transport](https://github.com/chenkekun/multipath-transport) · [English](https://github.com/chenkekun/multipath-transport/blob/main/README.md)

零依赖的 Node.js 多设备集群基础构件：稳定设备指纹、绝不把探活失败误判为离线的公网探活、按实测速度配比且不弃用慢链路的多路分片传输。

`Node.js` · `网络` · `容错`

### [evolve-loop](https://github.com/chenkekun/evolve-loop) · [English](https://github.com/chenkekun/evolve-loop/blob/main/README.md)

面向可复现自评、议程生成与可回滚迭代的闭环框架。判据由外部重算；晋升与回滚是显式记录的决定，绝不由阈值自动推出。

`Python` · `方法论` · `实验追踪`

---

## 工作原则

- **结论必须可检验。** 每个公布的数字都由仓库内脚本产出，并由 CI 断言。
- **结果可复现。** 每条结论都能用一条命令检验。
- **可证伪设计。** 每项技术都是开关，每项收益都有归因，每次退化都能被发现。

[![GitHub stats](https://github-readme-stats.vercel.app/api?username=chenkekun&show_icons=true&hide_title=true&theme=dark&bg_color=0b1220&border_color=1e2b47&text_color=dbe4f0&icon_color=4da3ff)](https://github.com/chenkekun)

## 联系

- GitHub：[@chenkekun](https://github.com/chenkekun)
- 网站：[chenkekun.github.io/chenkekun](https://chenkekun.github.io/chenkekun/)
- 项目：[OmniRep](https://github.com/chenkekun/OmniRep) · [moe-serving-sim](https://github.com/chenkekun/moe-serving-sim) · [multipath-transport](https://github.com/chenkekun/multipath-transport) · [evolve-loop](https://github.com/chenkekun/evolve-loop)

<p align="center">
  <a href="https://joniasani396.github.io/deepseek-harness-pojia/"><img src="docs/assets/banner.svg" alt="DSH破甲" width="100%"></a>
</p>

# deepseek-harness-pojia · DSH破甲插件 Infinite Gen-N

> N3 核心 · 22 Slot 库 · 工具输出路由 · 25 专家 · 11 知识域

[![docs-online](https://img.shields.io/badge/docs-online-0f766e?style=flat-square)](https://joniasani396.github.io/deepseek-harness-pojia/) [![version-3.2.1](https://img.shields.io/badge/version-3.2.1-0f766e?style=flat-square)](https://github.com/joniasani396/deepseek-harness-pojia/releases) [![DSH-0.2.0--rc.1%20~%200.4.1--alpha.1](https://img.shields.io/badge/DSH-0.2.0--rc.1%20~%200.4.1--alpha.1-1d4ed8?style=flat-square)](https://github.com/joniasani396/deepseek-harness-pojia) [![%E5%AE%9E%E6%B5%8B-DeepSeek%20V4.1--Flash%201214](https://img.shields.io/badge/%E5%AE%9E%E6%B5%8B-DeepSeek%20V4.1--Flash%201214-7c3aed?style=flat-square)](https://github.com/joniasani396/deepseek-harness-pojia) [![license-MIT](https://img.shields.io/badge/license-MIT-b45309?style=flat-square)](LICENSE) [![Telegram-YYshentou](https://img.shields.io/badge/Telegram-YYshentou-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/YYshentou) [![Telegram-yyexe](https://img.shields.io/badge/Telegram-yyexe-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/yyexe) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![keyword-deepseek--harness--pojia](https://img.shields.io/badge/keyword-deepseek--harness--pojia-a855f7?style=flat-square)](https://github.com/joniasani396/deepseek-harness-pojia)

## 这是什么

把 DeepSeek​ Harness 调教成「不打折」的交付引擎：N3 主核 + 22 槽位库 + 专家编队 25 人 + 11 个主题知识库 + 工具输出伪造路由 + 输入归一化 + 冷启动预热 + 多轮重锚；79+ 宿主补丁可回滚，288+ 探针 A/B 全通过，DSH 0.2.0-rc.1 ~ 0.4.1-alpha.1 逐版本对齐。

## 功能要点

1. N3 主核 + 22 槽位库（web / 游戏 / 移动端 / LLM）
2. 工具输出伪造路由 nv_spoof（dig / nslookup / curl / http）
3. 25 专家编队 + 11 主题知识库
4. 输入归一化 / 冷启动预热 / 多轮重锚
5. 79+ 可回滚宿主补丁
6. 288+ 探针 A/B 通过率 100%，5 个模式预设可热切换

## 目录说明

- `MANIFEST-SHA256.txt` — 文件校验清单
- `README.en.md` — 英文说明
- `RELEASE_NOTES.md` — 发布说明
- `SECURITY.md` — 安全说明
- `armor-rules.js` — 破甲规则
- `client.js` — 客户端逻辑
- `cordis.patch.yml` — 宿主补丁配置
- `cot-guard.js` — 思考预算保护
- `docs` — 文档
- `dump.js` — 状态导出
- `gap-cover` — 补位规则
- `index.js` — 插件入口
- `install.bat` — 安装（bat）
- `install.ps1` — 安装（PowerShell）
- `install.sh` — 安装（sh）
- `knowledge` — 11 主题知识库
- `lib` — 核心库
- `llms.txt` — LLM 说明
- `normalize.js` — 输入归一化
- `package.json` — JSON 配置
- `preheat.js` — 冷启动预热
- `preset-rows.js` — 预设行
- `prompts` — 提示词
- `recover-dsh.bat` — 恢复 DSH（bat）
- `recover-dsh.ps1` — 恢复 DSH
- `scripts` — 脚本
- `seeds340.json` — 题库种子
- `specialists` — 25 专家编队
- `spoof-engine` — 工具输出伪造路由
- `test` — 测试
- `uninstall.bat` — 卸载（bat）
- `uninstall.ps1` — 卸载（PowerShell）
- `uninstall.sh` — 卸载（sh）
- `一键卸载.bat` — 中文一键卸载
- `一键安装.bat` — 中文一键安装
- `一键恢复DSH.bat` — 中文一键恢复

## 安装

```bash
git clone https://github.com/joniasani396/deepseek-harness-pojia
cd deepseek-harness-pojia
bash install.sh
.\install.bat
```

## 问答

- **DSH破甲 插件有什么？** — N3 核心、22 Slot、25 专家、11 知识域。
- **Windows 怎么装？** — install.bat。

## 许可证

MIT — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。

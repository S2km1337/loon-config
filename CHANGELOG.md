# Changelog

## 2026-12-02
- 新增 `ALL.loon.conf`：由 ALL.yaml转换的 Loon 规则配置，提供可订阅的 raw URL。因为需要在 Loon 中通过 URL 直接订阅并更新。
- 修复 `AI节点` 筛选器的语法错误：Loon 筛选器只支持按节点名/地区，不支持按订阅名，改为 `NameRegex` 并默认等于「全部节点」；同步更新 README 使用说明。

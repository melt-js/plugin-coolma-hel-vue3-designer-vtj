# VTJ 设计器（Coolma HEL 插件）

这是 Coolma 集成的 VTJ 开源设计器静态构建，用于独立预览和 HEL 视图分发。它使用 VTJ 开源包，并通过 Coolma 提供的 AI 接口完成模型调用。

## 上游与许可

- 上游项目：[VTJ](https://gitee.com/newgateway/vtj)
- 上游包版本：`@vtj/*` `0.20.13`
- VTJ 上游许可证：[`licenses/VTJ-LICENSE.txt`](licenses/VTJ-LICENSE.txt)
- Coolma 集成代码许可证：[`LICENSE`](LICENSE)（副本见 [`licenses/COOLMA-LICENSE.txt`](licenses/COOLMA-LICENSE.txt)）
- 运行时依赖归属索引：[`licenses/THIRD-PARTY-NOTICES.md`](licenses/THIRD-PARTY-NOTICES.md)

VTJ 项目及其商标归上游权利人所有。本构建由 Coolma 集成维护，不代表 VTJ 官方发布或背书。

GitHub Pages 由独立仓库 [`melt-js/plugin-coolma-hel-vue3-designer-vtj`](https://github.com/melt-js/plugin-coolma-hel-vue3-designer-vtj) 发布；Pages 只上传构建产物，不包含 Coolma 主仓库源码。

## 在 Coolma 中导入

已安装 Coolma Vue3 桌面端时，可点击或复制下面的协议链接，自动打开远程视图导入对话框：

```text
coolma://remote-view/import?metaUrl=https%3A%2F%2Fmelt-js.github.io%2Fplugin-coolma-hel-vue3-designer-vtj%2Fhel-meta.json
```

对应的远程清单地址是：

<https://melt-js.github.io/plugin-coolma-hel-vue3-designer-vtj/hel-meta.json>

客户端仍会执行来源信任、资源校验和导入确认。


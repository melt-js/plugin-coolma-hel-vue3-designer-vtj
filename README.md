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

## magic-api 数据源

在 API 管理选择“新增 API · magic-api 模式”，填写编辑器远程 URL（例如 `https://example.com/magic/web`）、账号和密码。登录后可模糊搜索接口名称、分组、路径和方法，预览返回适配并保存为标准 VTJ API；在页面数据源中选择该 API 即可绑定组件。支持完整 JSON、提取 `data`、字段路径和 `{ list, total }` 列表适配。

已绑定的 magic-api 接口可直接点击列表右侧铅笔按钮，修改接口绑定、调用名称、请求格式与返回适配；点击接口名称进入原生请求配置和接口测试。普通 API 的铅笔按钮仍打开原生编辑框。

连接按项目保存在独立本地 IndexedDB，token 使用 AES-GCM 与不可导出的 CryptoKey 保存；密码不保存。管理 token 仅用于目录和详情查询，业务接口的鉴权头在弹框中独立配置并加密保存。此加密只减少明文落盘，不防御同源恶意脚本。退出会删除本地会话；401/403 会清除失效 token。项目 DSL、历史、Vue 出码和静态构建不携带账号、密码、token、远程脚本或接口响应样本。跨设备导入项目需要重新登录并绑定本地连接；导出的 SFC 仍需在目标应用接入请求适配器与自身鉴权，不能独立恢复本机登录态。

服务需允许页面来源跨域访问，并暴露 `magic-token` 响应头。CSP、CORS 和网络失败直接在弹框显示错误；本插件不代理或绕过这些限制。构建最后自动执行 `audit:public`，拒绝环境凭据、私钥、源码映射、本机路径及数据库等非公开文件进入产物；该检查不等于任意未知秘密的完整审计。

## 在 Coolma 中导入

已安装 Coolma Vue3 桌面端时，可点击或复制下面的协议链接，自动打开远程视图导入对话框：

```text
coolma://remote-view/import?metaUrl=https%3A%2F%2Fmelt-js.github.io%2Fplugin-coolma-hel-vue3-designer-vtj%2Fhel-meta.json
```

对应的远程清单地址是：

<https://melt-js.github.io/plugin-coolma-hel-vue3-designer-vtj/hel-meta.json>

客户端仍会执行来源信任、资源校验和导入确认。


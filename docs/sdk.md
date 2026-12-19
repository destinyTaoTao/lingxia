# 灵匣 JavaScript SDK · API 1

[应用规范](app-spec.md) · [宿主与权限](architecture.md) · [CLI 验证](cli.md)

本页给轻应用作者和运行时实现者定义同一份调用契约。方法名与限制均为设计目标，仓库暂未发布 SDK。

## 1. 调用约定

- 宿主在入口脚本运行前提供只读命名空间 `window.lingxia`。除事件订阅外，调用均返回 Promise。使用能力前等待 `app.ready()`。宿主外打开时可以运行纯网页逻辑；依赖 SDK 的页面应提示「请在灵匣中打开」。
- 成功返回表中规定的结构。失败拒绝并给出 `code`、可显示的 `message`、`retryable` 以及可选 `field`、`requestId`。用户取消文件选择返回 `CANCELLED`，页面保持原输入并允许重选，不提示程序损坏。
- 请求体只允许规定字段。宿主由发起调用的窗口会话确定安装实例、预览或正式环境、代码修订和有效授权。页面传入的自称 ID 不生效。请求有超时和大小限制；保存结果未知时不得自动重试产生第二个文件。
- 事件订阅同步返回取消订阅函数。关闭、重载或更新时解除订阅，废止临时句柄。迟到响应不得送入新页面。

## 2. 首版能力清单

表中「基础」表示无需另申请，宿主仍校验范围。其余名称与清单 `permissions` 逐字一致。

| 命名空间与方法 | 输入与返回 | 权限与约束 |
| --- | --- | --- |
| `app.ready()` | 返回 `id / name / version / apiVersion / dataVersion / mode / launch`。`mode` 为 `preview` 或 `installed` | 基础。`launch` 为首次唤起信息，不返回本机路径或账号 |
| `actions.onInvoke(handler)` | 当前窗口已运行时收到 `invocationId / actionId` | 基础。仅可接收本应用声明的动作。默认打开时 `actionId` 为空 |
| `theme.get()`、`theme.onChange(handler)` | 返回或通知 `scheme / accent / reducedMotion` | 基础。支持浅色、深色与减少动态效果。作者自行决定样式 |
| `window.setTitle(title)`、`window.resize(size)`、`window.close()` | 返回实际标题或尺寸，关闭返回受理状态 | 基础。只影响自己，宿主保留应用名称与预览标识，不允许越界、透明覆盖或创建任意窗口 |
| `dialog.alert(message)`、`dialog.confirm(options)` | 提示完成或确认布尔值 | 基础。宿主标明应用来源。普通对话框不能批准能力或安装 |
| `storage.read(key)` | 返回 `exists / value / revision`。键不存在时 `exists=false`、`value=null` | `storage`。仅当前实例和当前环境 |
| `storage.write(key, value, expectedRevision)`、`storage.remove(key, expectedRevision)` | 条件写入或删除，返回新 `revision` | `storage`。旧修订拒绝且不修改数据 |
| `files.open(options)` | 可选 `accept / multiple`，返回文件列表，每项含临时 `handle`、文件名、类型、大小 | `files.open`。前台用户操作触发系统选择器，过滤器不是授权 |
| `files.read(handle)` | 返回选中文件的二进制数据 | `files.open`。仅能读当前会话已选文件，不接收绝对路径 |
| `files.save(options)` | 输入建议文件名、类型和完整字节，返回保存后的文件名与大小 | `files.save`。每次由用户选目标并确认替换，不返回永久写权限 |
| `clipboard.readText()`、`clipboard.writeText(text)` | 返回文本或写入成功状态 | 分别为 `clipboard.read`、`clipboard.write`。要求当前前台用户手势，读取另需明确确认 |

动作投递先后顺序必须可预测。冷启动从 `ready` 取初始动作，不重复发事件。启动期间的后续动作按到达顺序暂存，应用注册监听后再投递。相同 `invocationId` 在一次窗口会话中去重。没有处理器时给出可见提示并保留当前工作，禁止静默丢掉正在编辑的内容。

宿主提供主题值。后续可在示例中提供可选的主题变量、按钮、文件选择、空状态和预览布局，允许作者完全替换。首版无需绑定组件库。系统通知、应用自设全局热键、网络、模型和资产库接口均未进入 API 1。

## 3. 数据与文件

**数据区。** 键为 1–80 个 ASCII 字母、数字、短横线、下划线或点。值是可序列化 JSON。初始试验配额每值 256 KiB、每安装实例 8 MiB，以 UTF-8 序列化字节计。单键更新原子提交；相关字段放一个对象。修订值由宿主生成，删除后也不可复用旧修订。写冲突先重新读取，合并后再保存。不要用 `localStorage` 保存需要跨版本保证的唯一数据。

**文件。** 初始建议一次最多选 20 个文件，单个 16 MiB，合计 64 MiB。先读元信息，再按需读取。句柄绑定来源窗口、会话和选中的文件。文件失效、内容已变化或授权撤回时提示重选。应用只能建议文件名，宿主限制文件类型和覆盖操作。保存采用目标目录内暂存后替换，写入失败应保留旧文件。行为和限制在 M2 验证后锁定。

**预览。** 每份草稿有临时数据域。自动测试只用合成样例和虚拟选择器，不能发出真实系统写入或读取剪贴板。手动预览可在宿主明确授权后选文件和另存，不能自动复用正式版权限或数据。用户关闭试用后可显式清空草稿数据。验收默认从空数据开始。

**权限变化。** 有效权限取平台允许、包声明和用户授予的交集，并受窗口模式和当次手势约束。更新移除的权限立即失效，新增能力重新确认。授权取消后再次调用应返回拒绝。恢复旧版不恢复已经撤销的授权。

## 4. 错误语义

| 错误码 | 应用应做什么 |
| --- | --- |
| `INVALID_ARGUMENT`、`UNSUPPORTED_API` | 标出字段或提示版本要求，停止本次调用 |
| `PERMISSION_DENIED`、`USER_GESTURE_REQUIRED` | 解释所需动作，保留应用中其他功能，禁止循环弹窗 |
| `CANCELLED` | 恢复交互状态，保留输入 |
| `NOT_FOUND`、`HANDLE_EXPIRED`、`FILE_CHANGED` | 重新选择或明确提示内容变化 |
| `REVISION_CONFLICT` | 重读并由用户决定冲突合并。禁止强制覆盖 |
| `QUOTA_EXCEEDED`、`TOO_LARGE` | 提示限制、减小输入或导出数据 |
| `TIMEOUT`、`IO_ERROR`、`HOST_UNAVAILABLE` | 展示本次结果是否确定，允许检查后再试 |

运行时不将内部堆栈、用户名、完整路径、文件内容或剪贴板写入通用日志。平台诊断只保留关联标识、操作名、耗时与错误码。

## 5. 契约验证样例

- **参考图拼板**声明 `storage`、`files.open`、`files.save`。以 3 张合成图输入，拖动顺序，选择间距，导出 PNG。断言输出尺寸和颜色区块顺序。再次打开只恢复偏好，不恢复旧文件句柄。
- **纯文本整理**声明 `clipboard.write`，用户主动粘贴或输入，保留首次出现的行次序。无 `clipboard.read` 时不能主动取剪贴板，仍可复制结果。拒绝写入后可手动选择文本。
- **更新兼容**用旧版写入间距偏好，由新版读取并为新增背景色提供默认值。回退后旧版仍能读数据，编辑间距时保留不认识的背景色字段。

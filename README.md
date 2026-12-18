# 阅读书签 · Reading bookmarks

长会话读到一半时，把当前看到的段落存进本会话的书签夹。发出新问题后，即使 DSH 跟随到了底部，也可以回到原位置。

| 操作 | 快捷键 |
| :-- | :-- |
| 新增书签 | `Alt+Shift+M` |
| 跳到书签 | `Alt+Shift+J` |
| 打开管理面板 | `Alt+Shift+X`，或点击输入框旁的书签图标 |

有一个书签时直接跳转；有多个时，按 `1`–`9` 或 `↑` / `↓` 选中，再按 `Enter` 跳转，也可以直接点一项。第十条及以后的书签可用方向键选择。`Esc` 取消选择。管理面板支持「选择书签并跳转」、「写备注并保存」、修改备注及逐条删除；有自写备注时优先显示备注。保存新书签不会覆盖旧书签。

无需选中文字。书签跟随助手回复或用户消息的具体段落，默认用附近的小标题或一句话命名。原位置进入视野时，会在正文左侧留白出现橙色书签标志；窄到放不下图标时隐藏标志，不遮挡正文。较早的内容通过 DSH 原生历史分页加载；如果原文被移动、折叠或删除，可能跳到附近或提示原位置不可用。

原位置找不到、只能跳到附近，或快捷操作遇到错误时，面板关闭也会显示提示；提示短暂出现，不会抢焦点或改动滚动。按 `Esc` 可以提前关闭本会话的提示。

每个会话最多 100 条。书签位置、标题摘要和备注只保存在这个客户端，不跨设备同步，也不改动会话记录。原有单条书签会保留；首次增加、编辑或删除时，当前会话迁移到多书签格式。

## Compatibility and development

Client-only bundle for DeepSeek Harness `0.2.2-rc.5` / `0.2.2`. It uses the Chat anchors from this release. Build with `npm run build`, then run `npm run check` and `npm test` (Node 22+). The generated Client has no dependencies beyond DSH's provided React. Install through DSH's Plugins page.

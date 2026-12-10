# TactLoom 隐私政策

**最后更新：2026-12-08**

TactLoom 是一个 Chrome 扩展：在网页上录制你的操作，之后按录制的内容与节奏回放。
这份政策说明它接触哪些数据、存在哪里、有没有离开你的电脑。
适用于本仓库发布的版本，以及 Chrome 网上应用店上架的版本。

一句话总结：**所有数据都留在你自己的浏览器里，这个扩展不联网、不上传、没有账号、没有统计。**

---

## 1. 收集什么，不收集什么

**不收集。** 这个扩展没有服务器，代码里没有任何网络请求（`fetch` / `XMLHttpRequest` /
`WebSocket` / `sendBeacon` 一个都没有），也不含任何第三方统计或崩溃上报 SDK。
开发者无法知道你是否安装了它、录了什么、跑了多少次。

扩展自身不发起任何网络请求。回放时的「打开网址」只是让浏览器跳转到你录制的地址，页面由浏览器照常加载。

## 2. 你在本机产生的数据

使用过程中，下面这些内容会被**保存在你本机的 Chrome 扩展存储里**（`chrome.storage`）：

| 数据 | 内容 | 存放位置 |
|---|---|---|
| 任务 | 你录制的步骤：动作类型、元素选择器、输入的内容、等待时长、条件与分支、变量 | `chrome.storage.local` |
| 目录 | 你给脚本分的类 | `chrome.storage.local` |
| 测试变量 | 开启测试模式后，你手改的变量，以及每次运行产生的变量值（可能含提取到的页面文字） | `chrome.storage.local` |
| 撤销快照 | 最近一次导入前的任务列表（用于「撤销」） | `chrome.storage.local` |
| 运行中状态 | 正在录制/执行的临时进度，浏览器重启即失效 | `chrome.storage.session` |
| 网址 | 录制到的「打开网址」步骤；保存任务时当前标签页的地址 | `storage.local` |
| 页面文字片段 | 用于定位元素的可见文字、标签、名称；「提取」步骤读到的文字（存在变量里） | `storage.local` |

其中**可能包含你输入过的内容**：录制「输入」动作时，输入框里填的值会原样存进步骤里。
如果那个输入框里填过密码、手机号、地址，它们也会被存下来 —— 但只存在你的电脑上。
所以**导出备份文件时要留意**：备份是明文 JSON，转发给别人就等于把这些内容一起给出去了。

## 3. 扩展会读页面内容，但不外传

为了找到「你点的是哪个元素」、判断「这一步的条件成不成立」，扩展需要读取当前页面的
DOM 结构和部分文本。这是它工作的前提，读取结果**只用于生成本地步骤和判断结果**，
不会离开你的设备。

## 4. 权限用途

| 权限 | 为什么需要 |
|---|---|
| `storage` | 把任务、目录、变量存到本机 |
| `tabs` | 在状态行显示当前标签页地址；录制/回放时定位到目标标签页 |
| `sidePanel` | 提供侧边栏界面 |
| `activeTab` | 你点「在页面上点选元素」时，临时获得当前页的访问权 |
| `<all_urls>`（主机权限） | 录制和回放发生在你自己选的任意网站上，扩展无法预知域名。内容脚本会随网页加载注入，但在你开始录制、运行任务、点选或预览之前，它不会读取或记录页面内容。 |
| 所有 frame（内容脚本） | 目标元素可能在 iframe 里，只在顶层 frame 注入会点不到 |

## 5. 第三方

没有。扩展不加载远程代码，所有代码随安装包分发；不使用任何第三方服务、CDN、字体或图标库。

## 6. 删除数据

- 删掉单个任务/目录：侧边栏里直接删
- 全部清空：在 `chrome://extensions` 里移除扩展，会连同 `chrome.storage` 一起清除
- 导出的备份文件在你自己的磁盘上，删除它由你决定

## 7. 儿童

本扩展不面向 13 岁以下儿童，也不收集任何人的个人信息。

## 8. 政策变更

如果实现发生变化（例如将来加入可选的云端同步），这份文件会同步更新，日期也会改。
由于本扩展不联网，任何涉及数据传输的功能都会是**明确可选**的，默认关闭。

## 9. 联系

问题或疑问请开 issue：<https://github.com/Sylphinford/TactLoom-release/issues>

---

## English summary

TactLoom records browser actions and replays them locally. It has **no server and makes no
network requests** — there is no analytics, telemetry, account, or third-party SDK. Everything
you record (steps, selectors, typed values, variables, logs) is stored only in your own browser
via `chrome.storage`; nothing is transmitted to the developer or anyone else. The extension reads
page content solely to locate elements and evaluate conditions, and that data never leaves your
device. Exported backups are plain JSON written to your own disk — treat them as sensitive if you
recorded anything private. Removing the extension deletes all stored data.

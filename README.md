# 山之間 SHAN ZHI JIÀN

**当代季节料理 · CONTEMPORARY SEASONAL GASTRONOMY**

> 自然有自己的时间。
> 山野之间，四时有味。
> Some things are worth the journey.

「間」是这间小厨的精神内核：山与山之间有空间，季节与季节之间有过渡，食材与料理之间有分寸，人与自然之间，也应保持恰当的距离。菜单不是一份固定不变的清单，而是一份随自然更替的季节记录。

本仓库是 Muse 空间「山之間 SHAN ZHI JIÀN」的备份与本地测试版，备份于 **2026-12-24**，共 **41 道菜、5 套节日套餐**。

## 目录

| 路径 | 内容 |
|---|---|
| `web/index.html` | 自包含单文件本地测试版：菜单、四季、节日套餐、酒水、菜谱库（可新增/编辑/删除、更换菜品图片、导出 JSON），数据内嵌，不依赖外网 |
| `backup/data.json` | 空间导出的完整数据（dishes + sets），导出日期 2026-12-24 |
| `backup/菜单与菜谱.md` | 人类可读版：全部菜品按分类，含材料 / 做法 / 摆盘 / 搭配，及节日套餐列表 |

## 本地测试

下载本仓库（GitHub 页面 **Code → Download ZIP**，或 `git clone`）后：

- **最简单**：直接双击打开 `web/index.html`，浏览器即可浏览（`file://` 可用，无需服务器、无需联网）。
- 或在仓库根目录起一个静态服务器：

  ```bash
  python3 -m http.server 8000
  # 浏览器打开 http://localhost:8000/web/
  ```

本地版的菜谱新增/编辑/删除与换图保存在这台电脑浏览器的 localStorage 里，**不会回写 Muse 空间**；改完可用页面里的「导出 JSON」留存。空间版是主账本，本地版是离线副本与测试场。

## 设计

矿物质色系：Warm Limestone `#E9E5DC`、Soft Ivory `#F5F3EE`、Charcoal `#292A27`、Deep Earth `#514B42`、Moss Green `#737A68`、Warm Light `#C7AA80`。衬线标题、大量留白、编辑式排版。

---

山之間 SHAN ZHI JIÀN · Between Mountains and Seasons · 自然有自己的时间。

<p align="center">
  <a href="https://github.com/norepfy/pi-buff"><img src="assets/pi-footer.svg" width="96" height="96" alt="pi-footer"></a>
</p>

<h1 align="center">pi-footer</h1>

<p align="center">
  <a href="README.md">English</a> · <a href="https://github.com/norepfy/pi-buff">pi-buff</a>
</p>

在 Pi 的交互式底栏中常显当前模型——宽屏下与用量统计同行，窄屏下自动换行且不丢弃任何字段。

## 安装

```sh
pi install --local npm:pi-buff-footer
```

或使用 Git：`pi install --local git:github.com/norepfy/pi-footer`。请只选一种来源（`pibuff` 使用 Git）；切换前先在原安装范围移除旧来源。

重启 Pi 或运行 `/reload` 即可自动生效。调整终端宽度可查看自适应换行效果。

- **用户级安装：** 去掉 `--local`。
- **卸载：** 使用相同范围运行 `pi remove --local npm:pi-buff-footer`（Git 安装用 `pi remove --local git:github.com/norepfy/pi-footer`）。
- **本地开发：** 可安装可信的本地工作树 `pi install --local /absolute/path/to/pi-footer`（需保留该目录）。

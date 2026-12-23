# pi-flex-footer

[English](README.md)

在 Pi 的交互式底栏中显示当前模型。终端较宽时，模型名与用量统计共享一行；空间不足时自动换行，不丢弃任何字段。

## 安装

```sh
pi install --local git:github.com/norepfy/pi-flex-footer
```

去掉 `--local` 即为用户级安装。卸载时使用相同范围执行 `pi remove --local git:github.com/norepfy/pi-flex-footer`。

本地开发时可改为安装可信的本地工作树：`pi install --local /absolute/path/to/pi-flex-footer`（需保留该目录）。

重启 Pi 或运行 `/reload`，底栏会自动生效。调整终端宽度即可看到自适应布局。

# 常见问题

## 1、支持获取历史文章吗？

不支持

## 2、HTML 无法转 PDF

### 一、自行排查步骤

1. 检查配置文件（`config.yaml`）是否启动转`PDF`功能

2. 确认你的操作系统，如果不是Window自行安装 `wkhtmltopdf `

   1. 配置 `path` 环境变量自行百度， 或在 `config.yaml`配置文件中填写安装路径

        ```yaml
        wkhtmltopdf:
        # true 开启 false 关闭 默认关闭
        enable: true
        # linux 例如：/usr/local/wkhtmltopdf/bin/
        # window 例如：E:\Program Files\wkhtmltopdf\bin
        path:
        ```

3. 打开 cmd 或 终端工具执行`wkhtmltopdf`，输出结果如图表示环境正常

![cmd](./access/cmd.jpg)

### 二、exec: "wkhtmltopdf": cannot run executable found relative to current directory

删除安装包装自带的`wkhtmltopdf.exe`
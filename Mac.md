## Mac 

出现 `permission denied`  表示没有权限

```
(base) mac@macdeMacBook-Pro-3 ~ % /Users/mac/Desktop/wxdown-1.0.0-darwin-amd64/wxdown
zsh: permission denied: /Users/mac/Desktop/wxdown-1.0.0-darwin-amd64/wxdown
```

添加执行权限

```bash
(base) mac@macdeMacBook-Pro-3 ~ % chmod +x /Users/mac/Desktop/wxdown-1.0.0-darwin-amd64/wxdown
```

双击 `wxdown` 启动或命令启动

```bash
(base) mac@macdeMacBook-Pro-3 ~ %  /Users/mac/Desktop/wxdown-1.0.0-darwin-amd64/wxdown
```



## Mac电脑显示“打不开“XXX”，因为它来自身份不明的开发者的解决办法

打开 「系统偏好设置->安全与隐私->通用」 选项卡，查看是否有 「任何来源」 的选项.
# 资产簿

离线可用的个人资产统计 PWA：总资产以 CNY 统计（支持 CNY/USD/HKD/SAR 账户）、账户间转账、按日期记账、资产走势；黄金/股票等分类资产单独录入统计（不计入总资产）；Excel 导出。

- 在线地址：https://yinchangma.github.io/zichanbu/
- 手机 Chrome 打开后：菜单 →「安装应用 / 添加到主屏幕」
- 所有数据只保存在手机本地浏览器（localStorage），不上传任何服务器；建议定期在「设置 → 备份数据」导出备份。

## 文件

- `index.html`：全部界面与逻辑（无外部依赖）
- `sw.js`：Service Worker，缓存优先，保证断网可用。修改代码后把 `CACHE` 版本号加一。
- `manifest.webmanifest`、`icons/`：安装到主屏幕用

## 本地调试

```
python -m http.server 8737
```

浏览器打开 http://localhost:8737 。手机 USB 调试：`adb reverse tcp:8737 tcp:8737` 后手机打开 http://localhost:8737 （注意 localhost 与 github.io 的数据是分开的）。

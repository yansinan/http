# http — Air724UG / ESP32 嵌入式设备 Web 配置界面

配套 Luatools 使用的设备端 Web 页面集合，通过 `custom.lua` 挂载到设备的 Web 服务根目录。

| 文件 | 说明 |
|---|---|
| `custom.lua` | 设备端入口脚本（把本目录挂到 HTTP 服务） |
| `index.html` / `view.html` | 桌面端主页面 |
| `mobile.html` / `mobile_browse.html` / `mobile_view.html` / `mobile_equalizer.html` | 移动端页面 |
| `vlm.html` / `vlm_export.html` | 导出相关页面 |
| `requests/` | 设备端请求处理（README.txt 描述了可用命令） |
| `css/` `js/` `images/` `dialogs/` | 静态资源 |

## 部署

把整个目录上传到设备文件系统，用 Luatools 的「上传文件系统」写入后重启 HTTP 服务即可。

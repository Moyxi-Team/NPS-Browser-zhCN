# NPS Browser 0.95 中文版

PSVita 的 NPS Browser 0.95 简体中文整合版，含 aria2 多线程下载、NND 解密增强、列表信息增强与界面汉化。

## 内容

- `NPS Browser 0.95.exe`：主程序（中文版）
- `aria2\aria2c.exe`：随包内置的下载后端，解压即用
- `NPDRMtoMai.exe`：NND 解密工具（中文日志）
- `NPSNndEntry.dll`、`NPSAriaBridge.dll`：菜单与下载桥接组件

## 主要改动

1. 主界面列：游戏ID、区域、标题、DLC、游戏大小、系统要求、类型、最后修改时间
2. 游戏大小取自 pkg 直链真实大小，本地缓存 `nps_sizes.txt`
3. 标题中的系统要求剥离到「系统要求」列，整列悬停提示 reF00D 说明
4. 列表支持左/中/右对齐切换，状态保存到 `nps_ui.txt`
5. 「发布日期」区间筛选
6. aria2 后端：16 线程，速度列显示线程与进行数，10 秒无进展自动回退原版下载
7. NND 解密支持本地游戏库与任意目录、批量顺序解密
8. 「更新下载(U)」入口与启动检查更新，指向 GitHub / 发布页 / 分享页

## 版本

`version.txt` 为当前版本号，格式 `YYYYMMDD`，同日多次发布追加后缀。

## 交流

- 发布页：https://tieba.baidu.com/p/11332212226?fr=personpage
- 分享页：https://pan.baidu.com/s/1HoPEiGW-X22hPNJXGDShyA?pwd=k4jd （提取码 k4jd）

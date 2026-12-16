# MouseTray
Magic Mouse 2 托盘工具（用户态）
=====================================
适用：Windows 11 + Magic Mouse 2（VID 004C / PID 0269），已装 Boot Camp 微软签名驱动 applewirelessmouse
不装内核驱动、不改系统设置，全部用户态实现。

一、启动
  双击 MagicMouseTray.exe，常驻系统托盘（灰色鼠标图标）。
  · 双击托盘图标 = 打开设置
  · 右键托盘图标 = 设置 / 启用-关闭增强 / 退出
  · 带参数 --settings 启动可直接弹出设置窗

二、设置的五个页签
  [滚动]
    平滑滚动         把一格滚轮（120 单位）拆成多小步，滑动更顺
    平滑步数         2–12，越大越细腻越慢
    滚动速度倍率     0.25x – 4.00x
    自然滚动（垂直） 方向反转，内容跟随手指
    自然滚动（水平） 横向方向反转
    快速连滚时加速   连滚间隔小于 55ms 时速度 ×1.6
    横向死区         抑制误触的横向抖动（0–240）

  [按键]
    中键功能：默认中键 / 双击左键 / 回车键 / 自定义按键（字母、F1–F12、方向键、Win/Alt/Ctrl 等）

  [设备]
    显示驱动安装状态、HID 设备节点枚举；点“刷新”可重新读取

  [调试]
    记录设备原始报文（Raw Input，30 秒）→ %APPDATA%\MagicMouseTray\raw_log.txt
    只记录不解码，用于后续解析触摸坐标/手势/电量

  [通用]
    开机自动启动（写入 HKCU\...\CurrentVersion\Run）

三、配置文件
  %APPDATA%\MagicMouseTray\settings.ini
  改完点“保存并应用”立即生效，无需重启程序。

四、当前做不到的（驱动层限制，非本程序问题）
  · 双指滑动切虚拟桌面 / 任务视图：需要读取触摸坐标，但该鼠标只暴露一个 HID 集合，
    且打开设备句柄被系统拒绝（Access Denied），用户态拿不到坐标
  · 电量百分比：驱动不暴露电池特征报告，同样读不到
  · 压力感应 / 触觉反馈：硬件本身没有

五、退出与清理
  托盘右键 → 退出。程序不写系统目录，只写 %APPDATA%\MagicMouseTray 一个文件夹；
  若开启过开机自启，退出前请在设置里取消勾选，或删除
  HKCU\Software\Microsoft\Windows\CurrentVersion\Run 下的 MagicMouseTray 值。



## 正确安装 [CM13 与 gapps](https://wiki.cyanogenmod.org/w/User:PsychoI3oy#Fixing_CyanogenMod_13.0_gapps_crashes)

MM 要求在第一次开机的时候 gapps 在 /system 分区里, 否则 gapps 将没有获取足够的权限, 以下操作假设 TWRP

1. 清除 -> 高级清除 -> 格式化 /system (或者直接刷 1.WipeSystem.zip)
1. 刷 CM
1. 刷 6.0 gapps
1. 挂载 /data
1. 文件管理器, 找到 /data/system/users/0/runtime-permissions.xml 并删除
1. 重启到系统

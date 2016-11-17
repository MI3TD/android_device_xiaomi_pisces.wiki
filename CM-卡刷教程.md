## 预备1. 允许写系统
初次打开 TWRP, 直接滑动允许写入

## 预备2. 恢复出厂设置
请先阅读 [[刷机教程 - 刷机必读|刷机教程]] 第 2 条

1. TWRP 主界面点右上角 "清除" 进去

    [[https://github.com/MI3TD/tutorialres/blob/master/cm/Main.png|alt=octocat]]

1. (如果你确信需要恢复出厂设置) 滑动确认恢复出厂设置

    [[https://github.com/MI3TD/tutorialres/blob/master/cm/0.1.1-FactoryReset.png|alt=octocat]]

1. (如果你确信不需要恢复出厂设置) 点击高级清除勾选 "Dalvik / ART cache", 滑动执行即可

    [[https://github.com/MI3TD/tutorialres/blob/master/cm/0.1.2-DalvikCache.png|alt=octocat]]

## 1. 进入卡刷界面选择目录
1. TWRP 主界面点右上角 "安装" 进去

    [[https://github.com/MI3TD/tutorialres/blob/master/cm/Main.png|alt=octocat]]

1. 如果看不到卡刷包请滚动列表框到最底部, 如果还看不到请点击 "选择存储器", 选择后点确定, 自动进入 /sdcard (如果不是请手工浏览进去)

    [[https://github.com/MI3TD/tutorialres/blob/master/cm/1.1-SelectStorage.png|alt=octocat]]

1. (仅限放在子目录) 进入具体目录: 我的情况是放在 /sdcard/..romfiles, 因此需要点击 ..romfiles 目录, 即可看到 所有 ***.zip 卡刷包

    [[https://github.com/MI3TD/tutorialres/blob/master/cm/1.2-SelectFolder.png|alt=octocat]]

## 2. 选择 CM 卡刷包
1. 选择 WipeSystem 辅助包: 点击 A.WipeSystem.zip (参考上图操作后得到下图的样子)

    [[https://github.com/MI3TD/tutorialres/blob/master/cm/2.1-WipeSystem.png|alt=octocat]]

1. 选择 CM 卡刷包: 点击 "添加更多卡刷包", 点击 cm-****.zip, 操作同上 (操作后得到下图的样子)

    [[https://github.com/MI3TD/tutorialres/blob/master/cm/2.2-CM.png|alt=octocat]]

## 2.1 (可选) 加选其他卡刷包
1. 选择 扩大系统 卡刷包: 点击 "添加更多卡刷包", 点击 D.ResizeSystem.zip, 操作同上
1. 选择 gapps 卡刷包: 点击 "添加更多卡刷包", 点击 opengapps-***.zip, 操作同上
1. 选择 xposed 卡刷包: 点击 "添加更多卡刷包", 点击 xposed**.zip, 操作同上

如遇到空间不足请仔细阅读 [[刷机教程 - 刷机必读|刷机教程]] 

## 3. 执行刷机
(前面只是选择了包, 这个步骤的操作才开始刷系统)

1. (可选): 根据需要勾选 "安装完成后重启"

1. 开始刷机: 注意勾选滑动确认刷入

    [[https://github.com/MI3TD/tutorialres/blob/master/cm/2.2-CM.png|alt=octocat]]
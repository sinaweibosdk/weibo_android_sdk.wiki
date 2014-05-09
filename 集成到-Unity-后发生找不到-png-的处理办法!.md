1.首先你知道了如何制作 Unity 的 Android 插件, 知道了继续;
2.然后你集成这个 SDK 到你的 Unity 项目里, 直到导出 .apk 到手机上可以运行后继续;
3.如果授权时发生错误(小提示: Android SDK 有个 tool: monitor.bat, 可以查看手机运行的 log): 找不到 weibosdk_dialog_bg.9.png, 那么请将 weibosdkcore.jar 解压后, assets文件夹整个复制到 Unity 项目的: Assets/Plugins/Android/, 然后重新打包就可以了.
分析: Unity 打包时忽略了 jar 中的图片资源, 导致运行时找不到了, 手动添加到资源里就行了...好吧这是我个人的理解, 重点是这个方法有效, 哈哈!
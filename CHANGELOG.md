## 1.3.4
* Android SDK升级4.712.1582
* iOS SDK升级4.16.12

## 1.3.3
* Android SDK升级4.701.1571
* iOS SDK升级4.16.05

## 1.3.2
* Android SDK升级4.680.1550
* iOS SDK升级4.15.80

## 1.3.1
* Android SDK升级4.671.1541
* iOS SDK升级4.15.75
* 兼容UIScene生命周期，修复广告展示无效VC/Window问题，感谢[zeewell](https://github.com/zeewell)的[提交](https://github.com/gstory0404/flutter_tencentad/pull/48)

## 1.3.0
* Android SDK升级4.650.1520
* iOS SDK升级4.15.50

## 1.2.36
* 修复Android横幅广告尺寸显示异常，感谢[jacpy](https://github.com/jacpy)的[提交](https://github.com/gstory0404/flutter_tencentad/pull/45)

## 1.2.35
* android sdk升级4.640.1510
* ios sdk升级4.15.40
* 优化ios激励广告监听

## 1.2.34
* android sdk升级4.630.1500
* ios sdk升级4.15.30

## 1.2.33
* ios sdk升级4.15.22

## 1.2.32
* ios sdk回退4.15.10

## 1.2.31
* android sdk升级4.620.1490
* ios sdk升级4.15.21

## 1.2.30
* 修复ios sdk中包路径问题

## 1.2.29
* android sdk升级4.611.1481
* ios sdk升级4.15.20
* android隐私权限修改

## 1.2.28
* android高版本兼容

## 1.2.27
* android升级4.610.1480


## 1.2.26
* 新增安卓隐私合规，是否开启收集应用安装状态（感谢@[langyuxiansheng](https://github.com/langyuxiansheng) pr）

## 1.2.25
* android增加namespace


## 1.2.24
* android更新4.603.1473
* ios更新4.15.10

## 1.2.23
* android更新4.600.1470
* ios更新4.15.00
* 初始化新增android隐私设置androidPrivacy

## 1.2.22
* android更新4.591.1461
* ios更新4.14.90

## 1.2.21
* android升级4.562.1432
* ios升级4.14.63

## 1.2.19
* android升级4.542.1412
* ios升级4.14.45

## 1.2.19
* android升级4.541.1411
* ios升级4.14.42
* loadRewardVideoAd激励广告新增videoMuted控制视频是否静音播放

## 1.2.18
* android升级4.540.1410

## 1.2.17
* android升级4.531.1401
* ios升级4.14.32

## 1.2.16
* android kt升级1.6.10 gradle插件7.1.2

## 1.2.15
* android升级4.530.1400
* ios升级4.14.30

## 1.2.14
* android升级4.510.1380
* ios升级4.14.10

## 1.2.13
* 修复ios banner广告无法加载

## 1.2.12
* android 升级4.500.1370
* iOS 升级4.14.01

* ## 1.2.11
* android升级4.492.1362 兼容13

## 1.2.10
* fix bug

## 1.2.8
* android升级4.490.1361
* fix bug

## 1.2.7
* android升级4.490.1360
* ios升级4.13.90

## 1.2.6
* fix bug
* ios升级4.13.83
 
## 1.2.5
* fix bug


## 1.2.4
* 支持bidding模式


## 1.2.3
* ios错误日志优化

## 1.2.2
* android升级[4.482.1352](https://developers.adnet.qq.com/doc/android/union/union_version)
* ios升级[4.13.81](https://developers.adnet.qq.com/doc/ios/union/union_version)
* 
## 1.2.1
* android升级[4.13.65](https://developers.adnet.qq.com/doc/android/union/union_version)
* ios升级[4.13.65](https://developers.adnet.qq.com/doc/ios/union/union_version)

## 1.2.0
* 兼容Flutter3.0
* ios升级4.13.65

## 1.1.7
* 修复与flutter_pangrowth文件冲突问题

## 1.1.6
* 降低andorid编译版本

## 1.1.5
*Android sdk升级4.460.1330
*iOS sdk升级4.13.62

## 1.1.4
* android sdk升级4.441.1311聚合
* ios sdk升级4.13.41聚合

## 1.1.3
* 优化插屏激励广告

## 1.1.2
* 修复参数异常

## 1.1.1

* android sdk升级4.440.1310
* ios sdk升级4.13.40
* FlutterTencentad.register新增参数
```
  channelId 渠道id [FlutterTencentadChannel]
  personalized 是否开启个性化广告 [FlutterTencentadPersonalized]
```
* FlutterTencentadInteractionCallBack插屏广告回调新增激励奖励凭证id回调
```dart
FlutterTencentadInteractionCallBack(
    onVerify: (transId,rewardName,rewardAmount){
      print("广告奖励凭证id  $transId");
    }
),
```

## 1.1.0

* 1、ios部分使用OC重写
* 2、android sdk升级4.431.1301
* 3、ios sdk升级4.13.32

## 1.0.5

* 1、升级sdk版本


## 1.0.4

* 1、修复ios激励广告穿透参数


## 1.0.3

* 1、优化api
* 2、升级sdk版本


## 1.0.2

* 1、优化api
* 2、fix bug


## 1.0.1

* 1、新增激励广告扩展参数
* 2、fix bug

## 1.0.0

* 1、增加ios端广告
* 2、优化api

## 0.0.6

* 1、优化API

## 0.0.5

* 1、优化API

## 0.0.4

* 1、优化动态信息流/横幅/视频贴片广告加载方式

## 0.0.3

* 1、fix bug


## 0.0.2

* 1、完善android 激励广告、开屏广告、banner广告、动态信息流/横幅/视频贴片广告

## 0.0.1

* Describe initial release.
# 直播间UI配置
> 此配置现在仅支持观看端的分屏，即上下为视频文档的模式

# 图片自定义

关于SDK中的图片替换：
```c
/**
 自定义背景图  key值为 GSFastCustomPlayStopBackImage 等静态常量   value为图片路径
 */
@property (nonatomic, strong) NSDictionary *customBackImagePaths;
```

其相关的`key`值定义位于`GSFastConst`

```c
///只有音频的背景图片 大图
NSString * const GSFastCustomPlayOnlyAudioBackImage = @"GSFastCustomPlayOnlyAudioBackImage";
///只有音频的背景图片 小图
NSString * const GSFastCustomPlayOnlyAudioBackImageMini = @"GSFastCustomPlayOnlyAudioBackImage";
///暂停直播的背景图片
NSString * const GSFastCustomPlayStopBackImage = @"GSFastCustomPlayStopBackImage";
///无文档时的背景图片
NSString * const GSFastCustomPlayNoneDocBackImage = @"GSFastCustomPlayNoneDocBackImage";
///正在加载的背景图片 - 传入一个数组，内容为图片路径，按照序列从小到大
NSString * const GSFastCustomPlayLoadingImagePaths = @"GSFastCustomPlayLoadingImagePaths";
```

# 打赏数组设置（以分为单位，请勿传入不合法的参数）

```c
/**
 打赏数组
 */
@property (nonatomic, strong) NSArray *rewardArray;
```

数组存储 `NSNumber`或者`NSString`类型对象

如果需要使用打赏支付功能，需要导入[GSRewardKit](https://github.com/net263/GSRewardKit)

# 聊天、文档、问答模块设置

```c
/**
 模块 配置信息
 */
@property (nonatomic, assign) GSFastModuleStyle moduleStyle;
```
`GSFastModuleStyle` 枚举值如下:

```c
/**
 GSFastModuleStyle  -  视频下面的模块种类
 */
typedef NS_ENUM(NSInteger, GSFastModuleStyle) {
    GSFastModuleUnknown           = 0,            //未设置
    GSFastModuleDoc               = 1 << 0,       //文档模块  1
    GSFastModuleChat              = 1 << 1,       //聊天模块  2
    GSFastModuleQa                = 1 << 2,       //问答模块  4
    GSFastModuleIntroduction      = 1 << 3,       //简介模块  8
    GSFastModuleMemberList        = 1 << 4,       //人员列表模块    1
    GSFastModuleVodSection        = 1 << 5,
    GSFastModuleAllStyles   = (GSFastModuleDoc | GSFastModuleChat | GSFastModuleQa | GSFastModuleIntroduction),
    GSFastModuleVODAllStyles = (GSFastModuleDoc | GSFastModuleVodSection | GSFastModuleChat | GSFastModuleQa | GSFastModuleIntroduction)
};
``` 
> `GSFastModuleMemberList` 目前还无法使用

# 右上方弹出视图内容设置
```c
/**
 右上角 菜单栏配置信息
 */
@property (nonatomic, assign) GSFastPopupMenuStyle popupStyle;
```

相关枚举如下:

```c
/**
 GSFastPopupMenuStyle  -  视频右上角的弹出视图种类
 */
typedef NS_ENUM(NSInteger, GSFastPopupMenuStyle) {
    GSFastPopupMenuNone             = 0,            //未设置
    GSFastPopupMenuFaultReport      = 1 << 0,       //故障报告
    GSFastPopupMenuNetworkOptimization  = 1 << 1,   //优选网络
    GSFastPopupMenuOpenOrCloseVideo     = 1 << 2,   //打开关闭视频
};
```

# 顶部栏配置

```c
/**
 top bar栏配置信息
 */
@property (nonatomic, assign) GSFastTopBarStyle topStyle;
```
相关枚举如下：
```c
/**
 视频上方bar的栏目设置
 */
typedef NS_ENUM(NSInteger, GSFastTopBarStyle) {
    
//    GSFastTopBarBitStream           = 1 << 0,       //码流切换
    
    GSFastTopBarBarrage             = 1 << 1,       //弹幕
    
    GSFastTopBarAllStyles = (GSFastTopBarBarrage),
    
};
```
# 视图表面悬浮按钮设置

```c
/**
 视频表面漂浮的按钮 设置
 */
@property (nonatomic, assign) GSFastLiveSurfaceButtonStyle surfaceStyle;
```

# 是否关闭画中画

指的是当文档全屏时，视频会以小窗口形式显示。

```c
/**
 是否关闭画中画功能 default is NO
 */
@property (nonatomic, assign) BOOL isClosePIP;
```

# 主题设置

主题风格设置

```c
/**
 主题背景 配置信息
 */
@property (nonatomic, assign) GSFastThemeStyle themeStyle;
```

枚举如下:
```c
/**
 主题风格
 */
typedef NS_ENUM(NSInteger, GSFastThemeStyle) {
    GSFastThemeBlack        =   0,       //黑色
    GSFastThemeWhite        =   1,       //白色
};
```

> 暂时只支持两种 即黑色和白色

# 配置实例

1. 获取单例，仅能配置分屏观看模式
```c
    self.config = [GSFastSDKConfig sharedInstance];
```
2. 配置右上角弹出栏
```c
    self.config.popupStyle = GSFastPopupMenuNetworkOptimization | GSFastPopupMenuFaultReport |GSFastPopupMenuOpenOrCloseVideo;
```
3. 配置表面按钮，如全屏，举手按钮是否显示
```c
    self.config.surfaceStyle = GSFastLiveSurfaceButtonAllStyles;
```
4. 暂时只能配置弹幕是否显示
```c
    self.config.topStyle = GSFastTopBarAllStyles;
```
5. 配置分屏模式下的模块，如文档，聊天是否显示
```c
    self.config.moduleStyle = GSFastModuleAllStyles;
```
6. 主题颜色
```c
self.config.themeStyle = GSFastThemeWhite;
```
7. 打赏数组配置
```c
self.config.rewardArray = @[@"1",@"2",@"3",@"4",@"5",@"6"];
```
8. 新老版本设置 – 新版观看为分屏，老版观看为竖屏
```c
self.config.isOldVersion = NO;
```
9. 自定义添加按钮
可以自定义添加按钮，仅在发布端竖屏，观看端竖屏，观看端分屏（右上角）生效
```c
    GSCustomButtonRef *ref = [[GSCustomButtonRef alloc]init];
    ref.normalImage = [UIImage imageNamed:@"打赏"];
    ref.useGenseeStyle = YES;
    ref.title = @"测试按钮";
    ref.moreImage = [UIImage imageNamed:@"nav_status_wifi@2x.png"];
    [GSFastSDKConfig sharedInstance].customButtonRefs = @[ref,ref,ref];
    [GSFastSDKConfig sharedInstance].customButtonAction = ^(id sender, int index, UIControlEvents event) {
        NSLog(@"custom action : %d",index);
    };
```
直播参数设置
```c
    GSConnectInfo * params = [GSConnectInfo new];
    params.domain = @"xxxx.gensee.com";
    params.serviceType = self.serviceType.selectedSegmentIndex;
//    params.loginName = self.loginName;
//    params.loginPassword = self.loginPassword;
    params.webcastID = @"xxxxxxxx";
//    params.roomNumber = @"44659778";
    params.nickName = @"展示互动";
    params.watchPassword = @"123456";
    params.oldVersion = NO;
    params.thirdToken = "xxxxxxxxxkey"
    params.oldVersion = NO;
```
如果使用过`RtSDK`和`PlayerSDK`，这里与`PlayerSDK`，`RtSDK`一致即可

 

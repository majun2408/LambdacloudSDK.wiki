# IOS SDK使用手册
## 概述
本文为览云SDK使用手册。包括SDK接入步骤，接口说明以及其使用方法，以及注意事项等。
## 接入步骤
1. 生成liblogsdk.a   
   - 下载工程到本地(下载链接：https://github.com/lambdacloud/LambdacloudSDK/tree/master/ios)
   - 使用Xcode打开该工程，点击Product->Clean
   - 点击Product->Build,运行该工程即可生成静态库
   - 查看Xcode左侧目录结构Products下，即可看到liblogsdk.a静态库
   - 合成真机和模拟器静态库

     ```
lipo -create /所在路径/Release-iphoneos/liblogsdk.a /所在路径/Release-iphonesimulator/liblogsdk.a -output /自定义路径/liblogsdk.a
     ```
   - 查看合成静态库架构,若查询结果为：liblogsdk.a are: arm7 i386 x86_64 arm64即为合成成功

     ```
lipo -info liblogsdk.a
     ```

2. 添加liblogsdk.a静态库及其头文件

   - 在xcode中，右键点击您的工程，选择Add Files to"XXX"（XXX为当前工程名称），添加合成liblogsdk.a静态库及其头文件
   - 在Added folders中，选择Create groups
   - 在Add to targets中，务必勾选当前工程

3. 添加引用库CoreTelephony.framework,SystemConfiguration.framework

   - 在Build Phases->Link Binary With Libraries中添加上述引用库

4. 添加必要字段
   - 为了使用定位需要在info.plist中添加字段key为:"NSLocationWhenInUseUsageDescription",Type为String,Value为任意字段。

4. 使用SDK

   - 在需要使用SDK中相关方法时，#import "xxx.h"即可（xxx.h为所需头文件名称）

5. 问题
  
   - 导入liblogsdk.a后运行工程报错：clang: error: linker command failed with exit code 1 (use -v to see invocation)
     解决方法：
     - 在Bulid Settings->Header Search Paths中添加头文件路径，在Build Settings->Library Search Paths中添加静态库路径

8. 示例

   - [示例地址][2]

## 接口简介

### 常用接口

#### 1.实时调试

该功能主要用于调试阶段实时查看调试结果。该借口位于LogAgent类中。

##### 1.1接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">setDebugMode:(BOOL)debug</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">打印SDK调试信息</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>debug</td>
      <td>BOOL</td>
      <td>能</td>
      <td>DEBUG信息，默认为false</td>
   </tr>
</table>

##### 1.2示例

```
//在SDK初始化时调用
//在调试阶段，进行调试可实时输出SDK调试结果
//注意：在调试完毕后请删除该行代码。
[LogAgent setDebugMode:true];
```

####2.传入token

传入游戏相对应的token。该接口位于LogAgent类中。

#####2.1接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">setToken:(NSString *)token</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">传入token</td>
   </tr>
   <tr>
   <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>token</td>
      <td>NSString *</td>
      <td>否</td>
      <td>该游戏对应的token</td>
   </tr>
</table>

#####2.2示例

```
//在调用所有接口前调用
//若该游戏token为123456789
[LogAgent setToken:@"123456789"];
```

####3.设置缓存队列最大长度

该功能可自定义设置发送日志时缓存队列最大长度，从而避免日志数量过大同时缓存队列长度不够造成的部分日志发送失败。

#####3.1接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">setMaxQueueSize:(NSInteger)maxQueueSize</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">设置缓存队列最大长度</td>
   </tr>
   <td colspan="4">参数说明</td>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>maxQueueSize</td>
      <td>NSInteger</td>
      <td>能</td>
      <td>缓存队列最大长度，默认值为100</td>
   </tr>
</table>

#####3.2示例

```
//在需要修改时调用
//若游戏中会瞬时产生大量日志时，修改队列长度为10000
[LogAgent setMaxQueueSize:10000];
```

####4.用户渠道

该功能发送用户渠道信息，用于分析不同渠道用户行为。该接口在LogAgent类中。

#####4.1接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendChannelInfo:(NSString *)userId channelId:(NSString *)channelId properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">用户渠道信息</td>
   </tr>
   <tr>
   <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
    <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>channelId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>渠道ID</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####4.2示例

```
//若游戏中用户ID为"Lambdacloud",渠道ID为"豌豆荚",性别为男性的玩家。
NSString *userId = @"Lambdacloud";
NSString *channelId = @"豌豆荚";
NSMutableDictionary *properties = [[NSMutableDictionary alloc]initWithObjectsAndKeys:@"gender",@"男",nil];

[LogAgent sendChannelInfo:userId channelId:channelId properties:properties];
```

####5.用户登录与退出

该功能发送用户登录与退出信息，包括用户ID、服务器ID、时间等。该接口位于LogAgent类中。

#####5.1接口定义

######5.1.1用户登录接口

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="4">sendLoginInfo:(NSString *)userId serverId:(NSString *)serverId properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">用户登陆信息</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>serverId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户服务器ID</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######5.1.2用户退出接口

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendLogoutInfo:(NSString *)userId properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">用户退出应用信息</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####5.2示例

######5.2.1用户登录示例

```
//在游戏登录后调用
//若游戏中用户ID为"Lambdacloud"，登录服务器ID为"雪见城",性别为男性的玩家。
NSString *userId = @"Lambdacloud";
NSString *serverId = @"雪见城";
NSMutableDictionary *properties = [[NSMutableDictionary alloc]initWithObjectsAndKeys:@"gender",@"男",nil];

[LogAgent sendLoginInfo:userId serverId:serverId properties:properties];
```

######5.2.2用户退出示例

```
//在游戏退出时调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家。
NSString *userId = @"Lambdacloud";
NSMutableDictionary *properties = [[NSMutableDictionary alloc]initWithObjectsAndKeys:@"gender",@"男",nil];

[LogAgent sendLogoutInfo:userId properties:properties];
```

####6.用户标签

该功能的主要是为了给玩家标记不同的属性，从而分析相同标签下的玩家的用户行为。该接口位于LogAgent类中.

#####6.1接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendUserTag:(NSString *)userId tag:(NSString *)tag subTag:(NSString *)subTag</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">用户标签</td>
   </tr>
   <tr>
      <td colspan ="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>tag</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户标签，如：付费用户</td>
   </tr>
   <tr>
      <td>subtag</td>
      <td>NSString *</td>
      <td>是</td>
      <td>用户子标签：如：付费用户—小额付费用户</td>
   </tr>
</table>

#####6.2示例

```
//在需要时调用
//若游戏中用户ID为"Lambdacloud",用户标签为"付费用户",用户子标签为"小额付费用户"
[LogAgent sendUserTag:@"Lambdacloud tag:@"付费用户" subTag:@"小额付费用户"];
```

####7.关卡统计

该功能主要用于用户开始关卡，完成关卡以及失败关卡的统计。该接口位于LogAgent接口中。

#####7.1接口定义

######7.1.1开始关卡

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendLevelBeginInfo:(NSString *)userId levelName:(NSString *)levelName properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">开始进入关卡</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>levelName</td>
      <td>NSString *</td>
      <td>否</td>
      <td>关卡名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######7.1.2完成关卡

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendLevelComleteInfo:(NSString *)userId levelName:(NSString *)levelName properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">完成关卡</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>levelName</td>
      <td>NSString *</td>
      <td>否</td>
      <td>关卡名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######7.1.3失败关卡

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3"> sendLevelFailInfo:(NSString *)userId levelName:(NSString *)levelName properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">关卡失败信息</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>levelName</td>
      <td>NSString *</td>
      <td>否</td>
      <td>关卡名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####7.2说明

 - 在游戏关卡开始后调用sendLevelBeginInfo,关卡完成后调用sendLevelCompleteInfo,关卡失败后以及在用户主动退出游戏时调用sendLevelFailInfo。
 - sendLevelBeginInfo与sendLevelCompleteInfo/sendLevelFailInfo必须成对调用，开始---结束/失败的levelName必须一致。
 - 开始---结束/失败可嵌套使用。由于同一条时间线上只能执行一个关卡，因此只能如以下正确示例方法嵌套使用：
   - 正确示例：开始关卡1---开始关卡2---结束关卡2/关卡2失败---结束关卡1/关卡1失败。
   - 错误示例：开始关卡1---开始关卡2---结束关卡1/关卡1失败---结束关卡2/关卡2失败。
 - 不遵循以上规则可能会造成以下问题：
   - 由于只调用了sendLevelBeginInfo或者levelname前后不一致，都会造成系统统计只有开始没有结束。从而导致数据异常。
   - 由于没有在用户退出游戏时调用sendLevelFailInfo，也会造成系统统计只有开始没有结束。从而导致数据异常。
   - 由于调用方法为开始-开始或者结束/失败-结束/失败，从而导致系统无法识别该数据，从而导致数据异常。
   - 由于嵌套使用不当造成数据异常。

#####7.3示例

######7.3.1关卡开始示例

```
//关卡开始后调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家开始闯关"勇闯恶龙谷"。
NSMutableDictionary *properties = [[NSMutableDictionary alloc]initWithObjectsAndKeys:@"gender",@"男",nil];

[LogAgent sendLevelBeginInfo:@"Lambdacloud" levelName:@"勇闯恶龙谷" properties:properties];
```

######7.3.2关卡完成示例

```
//关卡完成后调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家完成闯关"勇闯恶龙谷"。
NSMutableDictionary *properties = [[NSMutableDictionary alloc]initWithObjectsAndKeys:@"gender",@"男",nil];

[LogAgent sendLevelCompleteInfo:@"Lambdacloud" levelName:@"勇闯恶龙谷" properties:properties];
```

######7.3.3关卡失败示例

```
//关卡失败后或用户主动退出游戏时调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家闯关"勇闯恶龙谷"失败。
NSMutableDictionary *properties = [[NSMutableDictionary alloc]initWithObjectsAndKeys:@"gender",@"男",nil];

[LogAgent sendLevelFailInfo:@"Lambdacloud" levelName:@"勇闯恶龙谷" properties:properties];
```

####8.任务统计

该功能主要用于用户开始任务，完成任务以及任务失败的统计。该接口位于LogAgent类中。

#####8.1接口定义

######8.1.1开始任务

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendTaskBeginInfo:(NSString *)userId taskName:(NSString *)taskName properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td colspan="3">接口说明</td>
      <td>开始任务</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>taskName</td>
      <td>NSString *</td>
      <td>否</td>
      <td>任务名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######8.1.2完成任务

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendTaskCompleteInfo:(NSString *)userId taskName:(NSString *)taskName properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">完成任务</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>taskName</td>
      <td>NSString</td>
      <td>否</td>
      <td>任务名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######8.1.3任务失败

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendTaskFailInfo:(NSString *)userId taskName:(NSString *)taskName properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">任务失败信息</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>taskName</td>
      <td>NSString *</td>
      <td>否</td>
      <td>任务名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####8.2说明

- 在游戏任务开始后调用sendTaskBeginInfo,任务完成后调用sendTaskCompleteInfo,任务失败后调用sendTaskFailInfo。
- sendTaskBeginInfo与sendTaskCompleteInfo/sendTaskFailInfo必须成对调用，开始---结束/失败的taskName必须一致。
- 开始---结束/失败可嵌套使用。任务与关卡不同在于在同一时间线上可执行多个任务，因此以下嵌套均可：
示例：开始关卡1---开始关卡2---结束关卡2/关卡2失败---结束关卡1/关卡1失败。
示例：开始关卡1---开始关卡2---结束关卡1/关卡1失败---结束关卡2/关卡2失败。
- 不遵循以上规则可能会造成以下问题：
 - 由于只调用了senlTaskBeginInfo或者Taskname前后不一致，都会造成系统统计只有开始没有结束。从而导致数据异常。

#####8.3示例

######8.3.1开始任务示例

```
//任务开始后调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家开始任务"寻找紫龙心"。
NSMutableDictionary *properties = [[NSMutableDictionary alloc]initWithObjectsAndKeys:@"gender",@"男",nil];

[LogAgent sendTaskBeginInfo:@"Lambdacloud" levelName:@"寻找紫龙心" properties:properties];
```

######8.3.2完成任务示例

```
//任务完成后调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家完成任务"寻找紫龙心"。
NSMutableDictionary *properties = [[NSMutableDictionary alloc]initWithObjectsAndKeys:@"gender",@"男",nil];

[LogAgent sendTaskCompleteInfo:@"Lambdacloud" levelName:@"寻找紫龙心" properties:properties];
```

######8.3.3任务失败示例

```
//任务失败后调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家执行任务"寻找紫龙心"失败。
NSMutableDictionary *properties = [[NSMutableDictionary alloc]initWithObjectsAndKeys:@"gender",@"男",nil];

[LogAgent sendTaskFailInfo:@"Lambdacloud" levelName:@"寻找紫龙心" properties:properties];
```

####9.道具统计

该功能主要用于统计用户在游戏内获得道具信息，购买道具信息，以及消耗道具信息。该接口位于LogAgent类中。

#####9.1接口定义

######9.1.1获得道具信息

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendGetItemInfo:(NSString *)userId itemName:(NSString *)itemName properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">获得道具信息</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
   <tr>
      <td>itemName</td>
      <td>NSString *</td>
      <td>否</td>
      <td>道具名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######9.1.2购买道具信息

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendBuyItemInfo:(NSString *)userId itemName:(NSString *)itemName properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">购买道具信息</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
   <tr>
      <td>itemName</td>
      <td>NSString *</td>
      <td>否</td>
      <td>道具名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######9.1.3消耗道具信息

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendConsumeItemInfo:(NSString *)userId itemName:(NSString *)itemName properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">消耗道具信息</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
   <tr>
      <td>itemName</td>
      <td>NSString *</td>
      <td>否</td>
      <td>道具名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####9.2示例

######9.2.1得到道具示例

```
//在游戏中获取到道具后调用
//若游戏中用户ID为"Lambdacloud"的玩家获得了道具"屠龙刀"。
[LogAgent sendGetItemInfo:@"Lambdacloud" itemName:@"屠龙刀" properties:NULL]
```

######9.2.2购买道具示例

```
//在游戏商城中中购买道具后调用
//若游戏中用户ID为"Lambdacloud"的玩家购买了道具"倚天剑"。
[LogAgent sendBuyItemInfo:@"Lambdacloud" itemName:@"倚天剑" properties:NULL]
```

######9.2.3消耗道具示例

```
//在游戏中消耗道具后调用
//若游戏中用户ID为"Lambdacloud"的玩家消耗了"能量水"。
[LogAgent sendConsumeItemInfo:@"Lambdacloud" itemName:@"能量水" properties:NULL]
```

####10.金币统计

该功能主要用于用户在游戏中获得金币，消耗金币的统计。该接口位于LogAgent中。

#####10.1接口定义

######10.1.1获取金币信息

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="4"> sendGainCoinInfo:(NSString *)userId coinType:(NSString *)coinType gain:(long)gain total:(long)total reason:(NSString *)reason properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">金币获取信息</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
   <tr>
      <td>coinType</td>
      <td>NSString *</td>
      <td>否</td>
      <td>金币获取类型</td>
   </tr>
   <tr>
      <td>gain</td>
      <td>long</td>
      <td>否</td>
      <td>金币获取数据</td>
   </tr>
   <tr>
      <td>total</td>
      <td>long</td>
      <td>否</td>
      <td>用户金币总数</td>
   </tr>
   <tr>
      <td>reason</td>
      <td>NSString *</td>
      <td>否</td>
      <td>金币获取来源</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######10.1.2消耗金币信息

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="4"> sendConsumeCoinInfo:(NSString *)userId coinType:(NSString *)coinType gain:(long)gain total:(long)total reason:(NSString *)reason properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">金币获取信息</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
   <tr>
      <td>coinType</td>
      <td>NSString *</td>
      <td>否</td>
      <td>金币消耗类型</td>
   </tr>
   <tr>
      <td>use</td>
      <td>long</td>
      <td>否</td>
      <td>金币消耗数据</td>
   </tr>
   <tr>
      <td>total</td>
      <td>long</td>
      <td>否</td>
      <td>用户金币总数</td>
   </tr>
   <tr>
      <td>reason</td>
      <td>NSString *</td>
      <td>否</td>
      <td>金币消耗原因</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####10.2说明

- 通过sendGainCoinInfo来统计获取金币信息，通过sendConsumeCoinInfo来统计消耗金币信息。
- 支持多类型金币统计。比如金币+钻石组合等。通过接口中coinType参数来指定金币类型。

#####10.3示例

######10.3.1获取金币信息示例

```
//在游戏中获取金币后调用
//若游戏中用户ID为"Lambdacloud",当前拥有"钻石"总数为100的玩家，在完成任务"寻找紫龙心"中获得了金币类型为"钻石",数量为"20"的金币。
[LogAgent sendGainCoinInfo:@"Lambdacloud" coinType:@"钻石" gain:20 total:100 reason:@"寻找紫龙心" properties:NULL];
```

######10.3.2消耗金币信息示例

```
//在游戏中消耗金币后调用
//若游戏中用户ID为"Lambdacloud",当前"钻石"总数为100的玩家购买"能量水"消耗了金币类型为"钻石",数量为"20"的金币。
[LogAgent sendConsumeCoinInfo:@"Lambdacloud" coinType:@"钻石" use:20 total:100 reason:@"购买能量水" properties:NULL];
```

####11.充值统计

该功能主要用于统计用户在游戏中充值费用信息。该接口位于LogAgent类中。

#####11.1接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendCurrencyPaymentInfo:(NSString *)userId orderId:(NSString *)orderId iapId:(NSString *)iapId amount:(NSString *)amount currencyType:(NSString *)currencyType paymentType:(NSString *)paymentType properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">充值信息</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>orderId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>订单号</td>
   </tr>
   <tr>
      <td>iapId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>In App Purchase (应用程序付费模式）</td>
   </tr>
   <tr>
      <td>amount</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户充值金额</td>
   </tr>
   <tr>
      <td>currencyType</td>
      <td>NSString *</td>
      <td>否</td>
      <td>货比类型</td>
   </tr>
   <tr>
      <td>paymentType</td>
      <td>NSString *</td>
      <td>否</td>
      <td>支付方式</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####11.2示例

```
//在游戏中充值后调用
//若游戏中用户ID为"Lambdacloud"的玩家通过"支付宝"充值了"100"元人民币("CNY")购买"大礼包",支付订单号为"123456"。
[LogAgent sendCurrencyPaymentInfo:@"Lambdacloud" orderId:@"123456" iapId:@"大礼包" amount:@"100" currencyType:@"CNY" paymentType:@"支付宝" properties:NULL];
```

####12.设备信息统计

该功能主要用于统计设备信息。该接口位于LogAgent类中。
默认发送所有设备信息包括:网络连接状态("getInternetConnectionStatus"),设备型号("getDeviceName"),运营商信息("getOperationInfo"),系统版本("getSystemOs"),位置信息("getLocation"),电量("getBatteryPower")
.
自定义设备信息:在methods参数中传入上述特定字段即可。

#####12.1接口定义
######12.1.1 默认发送所有设备信息

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendDeviceInfo:(NSString *)userId properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">设备信息,该接口默认发送所有设备信息</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>
######12.1.2 自定义发送设备信息

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendDeviceInfo:(NSString *)userId methods:(NSArray *)methods properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">设备信息,该接口默认发送所有设备信息</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>methods</td>
      <td>NSArray *</td>
      <td>否</td>
      <td>自定义发送设备信息字段</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####12.2示例

```
//若游戏中用户ID为"Lambdacloud"的玩家,默认发送所有设备信息
[LogAgent sendDeviceInfo:@"Lambdacloud" properties:NULL];

//若游戏中用户ID为"Lambdacloud"的玩家,发送设备名称以及系统版本
NSArray *methods = [[NSArray alloc]initWithObjects:@"getDeviceName",@"getSystemOs",@"getOperationInfo",nil];

[LogAgent sendDeviceInfo:@"Lambdacloud" methods:methods properties:NULL];
```

####13.自定义统计

该功能主要用于在游戏中的自定义统计。该接口位于LogAgent中。
#####13.1接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendCustomizedInfo:(NSString *)userId logType:(NSString *)logType properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">自定义日志</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>logType</td>
      <td>NSString *</td>
      <td>否</td>
      <td>日志类型</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####13.2示例

```
//需要上传自定义日志时调用
//若游戏中用户ID为"Lambdacloud"的玩家，需要上传日志类型为"play_time"来记录该用户玩此次游戏开始时间以及结束时间。
NSMutableDictionary *properties = [[NSMutableDictionary alloc]initWithObjectsAndKeys:@"2015-12-21T17:26:24.267+08:00",@"startTime",@"2015-12-21T16:26:24.267+08:00",@"stopTime",nil];

[LogAgent sendCustomizedInfo:@"Lambdacloud" logType:@"play_time" properties:properties];
```

###漏斗日志

####接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendCustomizedFunnel:(NSString *)
userId funnelType:(NSString *)funnelType stepName:(NSString *)stepName stepStatus:(NSString *)stepStatus description:(NSString *)description properties:(NSMutableDictionary *)properties</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">特定漏斗</td>
   </tr>
   <tr>
      <td colspan="4">参数说明</td>
   </tr>
   <tr>
      <td>参数</td>
      <td>类型</td>
      <td>能否为空</td>
      <td>参数说明</td>
   </tr>
   <tr>
      <td>userId</td>
      <td>NSString *</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>funnelType</td>
      <td>NSString</td>
      <td>否</td>
      <td>漏斗类型</td>
   </tr>
   <tr>
      <td>stepName</td>
      <td>NSString *</td>
      <td>否</td>
      <td>步骤名称</td>
   </tr>
   <tr>
      <td>stepStatus</td>
      <td>NSString *</td>
      <td>否</td>
      <td>步骤状态</td>
   </tr>
   <tr>
      <td>description</td>
      <td>NSString *</td>
      <td>否</td>
      <td>原因描述</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>NSMutableDictionary *</td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

####示例

```
//在需要时调用
//若游戏中用户ID为"Lambdacloud"的玩家。需要上传该玩家在"新手阶段"的漏斗日志,在"登录游戏"步骤,状态为"成功"。
[LogAgent sendCustomizedFunnel:@"Lambdacloud" funnelType:@"新手阶段" stepName:@"登录游戏" stepStatus:@"成功" description:NULL properties:NULL];
```

##注意事项

###保留字符

1. 在调用相应发送日志接口时，参数内不可包含"["，"]"，","字符。
2. 在调用相应发送日志接口时，参数内不可包含"日志类型"，"时间"，"用户"，"来源[客户端]"。

###保留字段

<table>
   <tr>
      <td>来源接口</td>
      <td>中文名</td>
      <td>保留字段</td>
   </tr>
   <tr>
      <td>sendChannelInfo:(NSString *)userId channelId:(NSString *)channelId properties:(NSMutableDictionary *)properties</td>
      <td>发送渠道日志</td>
      <td>ldp_channel_info、ldp_channelID</td>
   </tr>
   <tr>
      <td>sendLoginInfo:(NSString *)userId serverId:(NSString *)serverId properties:(NSMutableDictionary *)properties </td>
      <td>发送登录日志</td>
      <td>ldp_login、ldp_serverID</td>
   </tr>
   <tr>
      <td>sendLogoutInfo:(NSString *)userId properties:(NSMutableDictionary *)properties</td>
      <td>发送退出日志</td>
      <td>ldp_logout</td>
   </tr>
   <tr>
      <td>sendUserTag:(NSString *)userId tag:(NSString *)tag subTag:(NSString *)subTag</td>
      <td>发送用户标签日志</td>
      <td>ldp_user_tag、ldp_user_sub_tag</td>
   </tr>
   <tr>
      <td>sendLevelBeginInfo:(NSString *)userId levelName:(NSString *)levelName properties:(NSMutableDictionary *)properties</td>
      <td>发送进入关卡日志</td>
      <td>ldp_level_begin、ldp_level_name、ldp_status[begin]</td>
   </tr>
   <tr>
      <td>sendLevelCompleteInfo:(NSString *)userId levelName:(NSString *)levelName properties:(NSMutableDictionary *)properties</td>
      <td>发送完成关卡日志</td>
      <td>ldp_level_complete、ldp_level_name、ldp_status[complete]</td>
   </tr>
   <tr>
      <td>sendLevelFailInfo:(NSString *)userId levelName:(NSString *)levelName properties:(NSMutableDictionary *)properties </td>
      <td>发送闯关失败日志</td>
      <td>ldp_level_fail、ldp_level_name、ldp_status[fail]</td>
   </tr>
   <tr>
      <td>sendTaskBeginInfo:(NSString *)userId taskName:(NSString *)levelName properties:(NSMutableDictionary *)properties </td>
      <td>发送进入任务日志</td>
      <td>ldp_task_begin、ldp_task_name</td>
   </tr>
   <tr>
      <td>sendTaskCompleteInfo:(NSString *)userId taskName:(NSString *)levelName properties:(NSMutableDictionary *)properties  </td>
      <td>发送完成任务日志</td>
      <td>ldp_task_complete、ldp_task_name</td>
   </tr>
   <tr>
      <td>sendTaskFailInfo:(NSString *)userId taskName:(NSString *)levelName properties:(NSMutableDictionary *)properties </td>
      <td>发送任务失败日志</td>
      <td>ldp_task_fail、ldp_task_name</td>
   </tr>
   <tr>
      <td>sendGetItemInfo:(NSString *)userId itemName:(NSString *)itemName properties:(NSMutableDictionary *)properties</td>
      <td>发送获取道具日志</td>
      <td>ldp_item_get、ldp_item_name</td>
   </tr>
   <tr>
      <td>sendBuyItemInfo:(NSString *)userId itemName:(NSString *)itemName properties:(NSMutableDictionary *)properties</td>
      <td>发送购买道具日志</td>
      <td>ldp_item_buy、ldp_item_name</td>
   </tr>
   <tr>
      <td>sendConsumeItemInfo:(NSString *)userId itemName:(NSString *)itemName properties:(NSMutableDictionary *)properties</td>
      <td>发送消耗道具日志</td>
      <td>ldp_item_consume、ldp_item_name</td>
   </tr>
   <tr>
      <td>sendGainCoinInfo:(NSString *)userId coinType:(NSString *)coinType gain:(long)gain total:(long)total reason:(NSString *)reason properties:(NSMutableDictionary *)properties </td>
      <td>发送获得金币日志</td>
      <td>ldp_coin_gain、ldp_coin_type、gain、total、reason</td>
   </tr>
   <tr>
      <td>sendConsumeCoinInfo:(NSString *)userId coinType:(NSString *)coinType use:(long)use total:(long)total reason:(NSString *)reason properties:(NSMutableDictionary *)properties</td>
      <td>发送消耗金币日志</td>
      <td>ldp_coin_consume、ldp_coin_type、consume、total、reason</td>
   </tr>
   <tr>
      <td>sendDeviceInfo:(NSString *)userId properties:(NSMutableDictionary *)properties</td>
      <td>发送设备信息日志</td>
      <td>ldp_device_info、ldp_os_type、ldp_connection_status、ldp_device_name、ldp_imei、ldp_os_version、ldp_operator、ldp_screen</td>
   </tr>
   <tr>
      <td>sendCurrencyPaymentInfo:(NSString *)userId orderId:(NSString *)orderId iapId:(NSString *)iapId amount:(NSString *)amount currencyType:(NSString *)currencyType paymentType:(NSString *)paymentType properties:(NSMutableDictionary *)properties</td>
      <td>发送支付信息日志</td>
      <td>ldp_currency_payment、ldp_order_id、ldp_iap_id、ldp_amount、ldp_currency_type、ldp_payment_type</td>
   </tr>
   <tr>
      <td>sendCustomizedInfo(String userID, String logtype, Map<String, String> properties)</td>
      <td>发送自定义日志</td>
      <td>无</td>
   </tr>
   <tr>
      <td>sendCustomizedFunnel:(NSString *)
userId funnelType:(NSString *)funnelType stepName:(NSString *)stepName stepStatus:(NSString *)stepStatus description:(NSString *)description properties:(NSMutableDictionary *)properties</td>
      <td>发送漏斗日志</td>
      <td>ldp_step_name、ldp_step_status、ldp_desc</td>
   </tr>
  </table>

###时间格式约定

时间格式约定如下："yyyy-MM-dd'T'HH:mm:ss.SSSZ"

###日志格式介绍

1.格式Ⅰ

key[value]
示例:
```
//在游戏中获取金币后调用
//若游戏中用户ID为"Lambdacloud",当前"钻石"总数为100,性别为男性的玩家在完成任务"寻找紫龙心"中获得了金币类型为"钻石",数量为"20"的金币。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendGainCoinInfo("Lambdacloud", "钻石", 20, 120, "完成任务"寻找紫龙心"", properties);
//其中传入参数"钻石"发送日志格式为:ldp_coin_type["钻石"]

```

2.格式Ⅱ

Map
示例:
```
//在游戏中获取金币后调用
//若游戏中用户ID为"Lambdacloud",当前"钻石"总数为100,性别为男性的玩家在完成任务"寻找紫龙心"中获得了金币类型为"钻石",数量为"20"的金币。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendGainCoinInfo("Lambdacloud", "钻石", 20, 120, "完成任务"寻找紫龙心"", properties);
//其中传入参数properties发送日志格式为Map形式

```





  [1]: https://github.com/lambdacloud/LambdacloudSDK/tree/master/android
  [2]: https://github.com/lambdacloud/cocos2d-x/tree/v2/samples/Cpp/TestCpp/Classes/LambdacloudTest
  [3]: https://github.com/lambdacloud/LambdacloudSDK/tree/master/ios
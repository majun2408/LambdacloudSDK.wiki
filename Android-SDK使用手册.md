# Android SDK使用手册
## 概述
本文为览云SDK使用手册。包括SDK接入步骤，接口说明以及其使用方法，以及注意事项等。
## 接入步骤
1. 生成liblogsdk.jar库

   - 下载工程到本地([下载][1]）
   - 使用终端到工程目录下(android/logsdk)
   - 使用命令行生成liblogsdk.jar
   
     ```
      mvn package
     ```
   - 生成libsdklog.jar可在路径logsdk->target中查看

2. 在Android.mk文件中添加路径(请根据实际路径添加)

   ```
   LOCAL_SRC_FILES := \ 
   +$(LOCAL_PATH)/logsdk/android/source/LambdaClient.cpp \
+$(LOCAL_PATH)/logsdk/android/source/LambdaDevice.cpp \ 
   +$(LOCAL_PATH)/logsdk/android/source/LogSdkJniHelper.cpp \ 
+LOCAL_C_INCLUDES := $(LOCAL_PATH)/logsdk/android/include
   ```

3. 在proj.android/jni/android.mk中添加路径

   ```
   +LOCAL_C_INCLUDES += $(LOCAL_PATH)/../../../../../logsdk/android/include \
   ```

4. 在AndroidManifest.xml中添加uses-permission

   ```
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE"/>
   ```

5. 添加logsdk.jar到您的工程中

   - Eclipse ADT 17以上版本用户，在工程目录下新建一个文件夹名为libs，并将logsdk.jar拷贝至该文件夹下，之后刷新工程即可。
   - Eclipse ADT 17以下版本用户，在Eclipse中，右键点击工程名，properties->Java Build Path->Libraries->Add External JARs,然后添加liblogsdk.jar到工程中，并在Project Settings->Libraries中添加该库。
   - 其他IDE用户，请遵循相应设置方式载入该jar包。

6. 在工程中初始化LogSdkJniHelper

   ```
   //In main class,
   // please add this include 
   #include "LogSdkJniHelper.h"
   jint JNI_OnLoad(JavaVM *vm, void *reserved)
   {
      JniHelper::setJavaVM(vm);
      // please add this line
     lambdacloud::LogSdkJniHelper::setJavaVM(vm);
   ```

7. 在工程中初始化DeviceInfo

   ```
   // please add these import
   import android.content.Context;   
   import com.lambdacloud.sdk.android.DeviceInfo;

   public class YOURAPP extends Cocos2dxActivity{

    protected void onCreate(Bundle savedInstanceState){
      super.onCreate(savedInstanceState);
      // please add these lines
      Context context = getApplicationContext();
      DeviceInfo.init(context);
   ```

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
      <td colspan="3">debugLogSdk(boolean debug)</td>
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
      <td>boolean</td>
      <td>否</td>
      <td>DEBUG信息，默认为false</td>
   </tr>
</table>

##### 1.2示例

```
//在SDK初始化时调用
//在调试阶段，进行调试可实时输出SDK调试结果
//注意：在调试完毕后请删除该行代码。
LogAgent.debugLogSdk(true);
```

####2.传入token

传入游戏相对应的token。该接口位于LogAgent类中。

#####2.1接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">LogAgent.setToken(String token)</td>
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
      <td>String</td>
      <td>否</td>
      <td>该游戏对应的token</td>
   </tr>
</table>

#####2.2示例

```
//在调用所有接口前调用
//若该游戏token为123456789
LogAgent.setToken("123456789");
```

####3.设置发送间隔

该功能主要用于自定义设置每条日志发送的时间间隔。该接口位于LogAgent类中。

#####3.1接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">setSendInteval(int intevalInSecond)</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">设置发送日志时间间隔</td>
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
      <td>intevalInSecond</td>
      <td>int</td>
      <td>否</td>
      <td>发送日志时间间隔，默认值10秒</td>
   </tr>
</table>

#####3.2示例

```
//在需要修改时调用
//若需要修改间隔为100s
LogAgent.setSendInteval(100);
```

####4.设置缓存队列最大长度

该功能可自定义设置发送日志时缓存队列最大长度，从而避免日志数量过大同时缓存队列长度不够造成的部分日志发送失败。

#####4.1接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">setMaxQueueSize(int queueSize)</td>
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
      <td>queueSize</td>
      <td>int</td>
      <td>否</td>
      <td>缓存队列最大长度，默认值为100</td>
   </tr>
</table>

#####4.2示例

```
//在需要修改时调用
//若游戏中会瞬时产生大量日志时，修改队列长度为10000
LogAgent.setMaxQueueSize(10000);
```

####5.用户渠道

该功能发送用户渠道信息，用于分析不同渠道用户行为。该接口在LogAgent类中。

#####5.1接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendChannelInfo(String userID, String channelID,  Map&lt; String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>channelID</td>
      <td>String</td>
      <td>否</td>
      <td>渠道ID</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####5.2示例

```
//若游戏中用户ID为"Lambdacloud",渠道ID为"豌豆荚",性别为男性的玩家。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendChannelInfo("Lambdacloud", "豌豆荚", properties);
```

####6.用户登录与退出

该功能发送用户登录与退出信息，包括用户ID、服务器ID、时间等。该接口位于LogAgent类中。

#####6.1接口定义

######6.1.1用户登录接口

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="4">sendLoginInfo(String userID, String serverID,  Map&lt;String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
   <tr>
      <td>serverID</td>
      <td>String</td>
      <td>否</td>
      <td>用户服务器ID</td>
   </tr>
</table>

######6.1.2用户退出接口

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendLogoutInfo(String userID, Map&lt;String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####6.2示例

######6.2.1用户登录示例

```
//在游戏登录后调用
//若游戏中用户ID为"Lambdacloud"，登录服务器ID为"雪见城",性别为男性的玩家。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
sendLoginInfo("Lambdacloud", "雪见城", properties);
```

######6.2.2用户退出示例

```
//在游戏退出时调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
sendLoginInfo("Lambdacloud", properties);
```

####7.用户标签

该功能的主要是为了给玩家标记不同的属性，从而分析相同标签下的玩家的用户行为。该接口位于LogAgent类中.

#####7.1接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendUserTag(String userID, String tag, String subtag)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>tag</td>
      <td>String</td>
      <td>否</td>
      <td>用户标签，如：付费用户</td>
   </tr>
   <tr>
      <td>subtag</td>
      <td>String</td>
      <td>是</td>
      <td>用户子标签：如：付费用户—小额付费用户</td>
   </tr>
</table>

#####7.2示例

```
//在需要时调用
//若游戏中用户ID为"Lambdacloud",用户标签为"付费用户",用户子标签为"小额付费用户"
LogAgent.sendUserTag("Lambdacloud", "付费用户", "小额付费用户");
```

####8.关卡统计

该功能主要用于用户开始关卡，完成关卡以及失败关卡的统计。该接口位于LogAgent接口中。

#####8.1接口定义

######8.1.1开始关卡

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendLevelBeginInfo(String userID, String levelName, Map&lt;String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>levelName</td>
      <td>String</td>
      <td>否</td>
      <td>关卡名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######8.1.2完成关卡

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendLevelCompleteInfo(String userID, String levelName, Map&lt;String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>levelName</td>
      <td>String</td>
      <td>否</td>
      <td>关卡名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######8.1.3失败关卡

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendLevelFailInfo(String userID, String levelName, Map&lt;String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>levelName</td>
      <td>String</td>
      <td>否</td>
      <td>关卡名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####8.2说明

 - 在游戏关卡开始后调用LogAgent.sendLevelBeginInfo,关卡完成后调用LogAgent.sendLevelCompleteInfo,关卡失败后以及在用户主动退出游戏时调用LogAgent.sendLevelFailInfo。
 - LogAgent.sendLevelBeginInfo与LogAgent.sendLevelCompleteInfo/LogAgent.sendLevelFailInfo必须成对调用，开始---结束/失败的levelName必须一致。
 - 开始---结束/失败可嵌套使用。由于同一条时间线上只能执行一个关卡，因此只能如以下正确示例方法嵌套使用：
   - 正确示例：开始关卡1---开始关卡2---结束关卡2/关卡2失败---结束关卡1/关卡1失败。
   - 错误示例：开始关卡1---开始关卡2---结束关卡1/关卡1失败---结束关卡2/关卡2失败。
 - 不遵循以上规则可能会造成以下问题：
   - 由于只调用了LogAgent.sendLevelBeginInfo或者levelname前后不一致，都会造成系统统计只有开始没有结束。从而导致数据异常。
   - 由于没有在用户退出游戏时调用LogAgent.sendLevelFailInfo，也会造成系统统计只有开始没有结束。从而导致数据异常。
   - 由于调用方法为开始-开始或者结束/失败-结束/失败，从而导致系统无法识别该数据，从而导致数据异常。
   - 由于嵌套使用不当造成数据异常。

#####8.3示例

######8.3.1关卡开始示例

```
//关卡开始后调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家开始闯关"勇闯恶龙谷"。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendLevelBeginInfo("Lambdacloud", "勇闯恶龙谷", properties);
```

######8.3.2关卡完成示例

```
//关卡完成后调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家完成闯关"勇闯恶龙谷"。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendLevelCompleteInfo("Lambdacloud", "勇闯恶龙谷", properties);
```

######8.3.3关卡失败示例

```
//关卡失败后或用户主动退出游戏时调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家闯关"勇闯恶龙谷"失败。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendLevelFailInfo("Lambdacloud", "勇闯恶龙谷", properties);
```

####9.任务统计

该功能主要用于用户开始任务，完成任务以及任务失败的统计。该接口位于LogAgent类中。

#####9.1接口定义

######9.1.1开始任务

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3"> sendTaskBeginInfo(String userID, String taskName, Map&lt;String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>taskName</td>
      <td>String</td>
      <td>否</td>
      <td>任务名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######9.1.2完成任务

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendTaskCompleteInfo(String userID, String taskName, Map&lt;String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>taskName</td>
      <td>String</td>
      <td>否</td>
      <td>任务名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######9.1.3任务失败

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendTaskFailInfo(String userID, String taskName, Map&lt;String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>taskName</td>
      <td>String</td>
      <td>否</td>
      <td>任务名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####9.2说明

- 在游戏任务开始后调用LogAgent.sendTaskBeginInfo,任务完成后调用LogAgent.sendTaskCompleteInfo,任务失败后调用LogAgent.sendTaskFailInfo。
- LogAgent.sendTaskBeginInfo与LogAgent.sendTaskCompleteInfo/LogAgent.sendTaskFailInfo必须成对调用，开始---结束/失败的taskName必须一致。
- 开始---结束/失败可嵌套使用。任务与关卡不同在于在同一时间线上可执行多个任务，因此以下嵌套均可：
示例：开始关卡1---开始关卡2---结束关卡2/关卡2失败---结束关卡1/关卡1失败。
示例：开始关卡1---开始关卡2---结束关卡1/关卡1失败---结束关卡2/关卡2失败。
- 不遵循以上规则可能会造成以下问题：
 - 由于只调用了LogAgent.senlTaskBeginInfo或者Taskname前后不一致，都会造成系统统计只有开始没有结束。从而导致数据异常。

#####9.3示例

######9.3.1开始任务示例

```
//任务开始后调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家开始任务"寻找紫龙心"。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendTaskBeginInfo("Lambdacloud", "寻找紫龙心", properties);
```

######9.3.2完成任务示例

```
//任务完成后调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家完成任务"寻找紫龙心"。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendTaskCompleteInfo("Lambdacloud", "寻找紫龙心", properties);
```

######9.3.3任务失败示例

```
//任务失败后调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家执行任务"寻找紫龙心"失败。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendTaskFailInfo("Lambdacloud", "寻找紫龙心", properties);
```

####10.道具统计

该功能主要用于统计用户在游戏内获得道具信息，购买道具信息，以及消耗道具信息。该接口位于LogAgent类中。

#####10.1接口定义

######10.1.1获得道具信息

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendGetItemInfo(String userID, String itemName, Map&lt;String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
   <tr>
      <td>itemName</td>
      <td>String</td>
      <td>否</td>
      <td>道具名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######10.1.2购买道具信息

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendBuyItemInfo(String userID, String itemName, Map&lt;String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
   <tr>
      <td>itemName</td>
      <td>String</td>
      <td>否</td>
      <td>道具名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######10.1.3消耗道具信息

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendConsumeItemInfo(String userID, String itemName, Map&lt;String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
   <tr>
      <td>itemName</td>
      <td>String</td>
      <td>否</td>
      <td>道具名称</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####10.2示例

######10.2.1得到道具示例

```
//在游戏中获取到道具后调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家获得了道具"屠龙刀"。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendGetItemInfo("Lambdacloud", "屠龙刀", properties);
```

######10.2.2购买道具示例

```
//在游戏商城中中购买道具后调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家购买了道具"倚天剑"。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendBuyItemInfo("Lambdacloud", "倚天剑", properties);
```

######10.2.3消耗道具示例

```
//在游戏中消耗道具后调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家消耗了"能量水"。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendConsumeItemInfo("Lambdacloud", "能量水", properties);
```

####11.金币统计

该功能主要用于用户在游戏中获得金币，消耗金币的统计。该接口位于LogAgent中。

#####11.1接口定义

######10.1.1获取金币信息

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="4">sendGainCoinInfo(String userID, String coinType, long gain, long total, String reason,  Map&lt;String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
   <tr>
      <td>coinType</td>
      <td>String</td>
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
      <td>String</td>
      <td>否</td>
      <td>金币获取来源</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######11.1.2消耗金币信息

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="4">sendConsumeCoinInfo(String userID, String coinType, long use, long total, String reason, Map&lt;String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
   <tr>
      <td>coinType</td>
      <td>String</td>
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
      <td>String</td>
      <td>否</td>
      <td>金币消耗原因</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####11.2说明

- 通过LogAgent.sendGainCoinInfo来统计获取金币信息，通过LogAgent.sendConsumeCoinInfo来统计消耗金币信息。
- 支持多类型金币统计。比如金币+钻石组合等。通过接口中coinType参数来指定金币类型。

#####11.3示例

######11.3.1获取金币信息示例

```
//在游戏中获取金币后调用
//若游戏中用户ID为"Lambdacloud",当前"钻石"总数为100,性别为男性的玩家在完成任务"寻找紫龙心"中获得了金币类型为"钻石",数量为"20"的金币。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendGainCoinInfo("Lambdacloud", "钻石", 20, 120, "完成任务"寻找紫龙心"", properties);
```

######11.3.2消耗金币信息示例

```
//在游戏中消耗金币后调用
//若游戏中用户ID为"Lambdacloud",当前"钻石"总数为100,性别为男性的玩家购买"能量水"消耗了金币类型为"钻石",数量为"20"的金币。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendConsumeCoinInfo("Lambdacloud", "钻石", 20, 80, "购买"能量水"", properties);
```

####12.充值统计

该功能主要用于统计用户在游戏中充值费用信息。该接口位于LogAgent类中。

#####12.1接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendCurrencyPaymentInfo(String userID, String orderID, String iapID, String amount, String currencyType, String paymentType, Map&lt;String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>orderID</td>
      <td>String</td>
      <td>否</td>
      <td>订单号</td>
   </tr>
   <tr>
      <td>iapID</td>
      <td>String</td>
      <td>否</td>
      <td>In App Purchase (应用程序付费模式）</td>
   </tr>
   <tr>
      <td>amount</td>
      <td>String</td>
      <td>否</td>
      <td>用户充值金额</td>
   </tr>
   <tr>
      <td>currencyType</td>
      <td>String</td>
      <td>否</td>
      <td>货比类型</td>
   </tr>
   <tr>
      <td>paymentType</td>
      <td>String</td>
      <td>否</td>
      <td>支付方式</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####12.2示例

```
//在游戏中充值后调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家通过"支付宝"充值了"100"元人民币("CNY")购买"大礼包",支付订单号为"123456"。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendConsumeItemInfo("Lambdacloud", "123456", "大礼包", "100", "CNY", "支付宝", properties);
```

####13.设备信息统计

该功能主要用于统计设备信息。该接口位于LogAgent类中。 默认发送所有设备信息包括:网络连接状态("getInternetConnectionStatus"),设备型号("getDeviceName"),运营商信息("getOperationInfo"),系统版本("getSystemOs"),位置信息("getLocation"),电量("getBatteryPower") . 自定义设备信息:在methods参数中传入上述特定字段即可。

#####13.1默认设备信息
######13.1.1接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendDeviceInfo(String userID, Map&lt;String, String&gt; properties)</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">设备信息</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######13.1.2示例

```
//在SDK初始化时调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendDeviceInfo("Lambdacloud", properties);
```
#####13.2指定设备信息
######13.2.1接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendDeviceInfo(String userID, String methods, Map&lt;String, String&gt; properties)</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">设备信息</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>methods</td>
      <td>String</td>
      <td>否</td>
      <td>指定方法名，方法名之间使用","隔开，例如String menthods = "getSystemOs,getBatteryPower"</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

######13.2.2示例

```
//在SDK初始化时调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家,发送操作系统以及电量。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
String menthods = "getSystemOs,getBatteryPower";
LogAgent.sendDeviceInfo("Lambdacloud", methods, properties);
```

####14.设备应用统计

该功能主要用于统计设备应用信息。该接口位于LogAgent类中。
#####14.1接口定义
<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendAppList(String userID)</td>
   </tr>
   <tr>
      <td>接口说明</td>
      <td colspan="3">设备信息</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   
</table>

#####14.2示例

```
//在SDK初始化时调用
//若游戏中用户ID为"Lambdacloud"的玩家。
LogAgent.sendAppList("Lambdacloud");
```

####15.自定义统计

该功能主要用于在游戏中的自定义统计。该接口位于LogAgent中。
#####15.1接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendCustomizedInfo(String userID, String logtype, Map&lt;String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>logtype</td>
      <td>String</td>
      <td>否</td>
      <td>日志类型</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

#####15.2示例

```
//需要上传自定义日志时调用
//若游戏中用户ID为"Lambdacloud"的玩家，需要上传日志类型为"ldp_play_time"来记录该用户玩此次游戏开始时间以及结束时间。
Map<String,String> properties = new HashMap<String, String>();
properties.put("startTime", "2015-11-24'T'17:31:17.231");
properties.put("quitTime", "2015-11-24'T'18:23:12.254");
LogAgent.sendCustomizedInfo("Lambdacloud","ldp_play_time", properties);
```

###漏斗日志

####接口定义

<table>
   <tr>
      <td>接口定义</td>
      <td colspan="3">sendCustomizedFunnel(String userID, String funnelType, String stepName, String stepStatus, String description, Map&lt;String, String&gt; properties)</td>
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
      <td>userID</td>
      <td>String</td>
      <td>否</td>
      <td>用户ID</td>
   </tr>
   <tr>
      <td>funnelType</td>
      <td>String</td>
      <td>否</td>
      <td>漏斗类型</td>
   </tr>
   <tr>
      <td>stepName</td>
      <td>String</td>
      <td>否</td>
      <td>步骤名称</td>
   </tr>
   <tr>
      <td>stepStatus</td>
      <td>String</td>
      <td>否</td>
      <td>步骤状态</td>
   </tr>
   <tr>
      <td>description</td>
      <td>String</td>
      <td>否</td>
      <td>原因描述</td>
   </tr>
   <tr>
      <td>properties</td>
      <td>Map<String, String></td>
      <td>能</td>
      <td>其他特性</td>
   </tr>
</table>

####示例

```
//在需要时调用
//若游戏中用户ID为"Lambdacloud",性别为男性的玩家。需要上传该玩家在"新手阶段"的漏斗日志,在"登录游戏"步骤,状态为"成功"。
Map<String,String> properties = new HashMap<String, String>();
properties.put("gender","男");
LogAgent.sendCustomizedFunnel("Lambdacloud","新手阶段", "登录游戏", "成功", null, properties);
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
      <td>sendChannelInfo(String userID, String channelID, Map<String, String> properties) </td>
      <td>发送渠道日志</td>
      <td>ldp_channel_info、ldp_channelID</td>
   </tr>
   <tr>
      <td>sendLoginInfo(String userID, String serverID, Map<String, String> properties) </td>
      <td>发送登录日志</td>
      <td>ldp_login、ldp_serverID</td>
   </tr>
   <tr>
      <td>sendLogoutInfo(String userID, Map<String, String> properties) </td>
      <td>发送退出日志</td>
      <td>ldp_logout</td>
   </tr>
   <tr>
      <td>sendUserTag(String userID, String tag, String subtag)</td>
      <td>发送用户标签日志</td>
      <td>ldp_user_tag、ldp_user_sub_tag</td>
   </tr>
   <tr>
      <td>sendLevelBeginInfo(String userID, String levelName, Map<String, String> properties) </td>
      <td>发送进入关卡日志</td>
      <td>ldp_level_begin、ldp_level_name、ldp_status[begin]</td>
   </tr>
   <tr>
      <td>sendLevelCompleteInfo(String userID, String levelName, Map<String, String> properties) </td>
      <td>发送完成关卡日志</td>
      <td>ldp_level_complete、ldp_level_name、ldp_status[complete]</td>
   </tr>
   <tr>
      <td>sendLevelFailInfo(String userID, String levelName, Map<String, String> properties) </td>
      <td>发送闯关失败日志</td>
      <td>ldp_level_fail、ldp_level_name、ldp_status[fail]</td>
   </tr>
   <tr>
      <td>sendTaskBeginInfo(String userID, String taskName, Map<String, String> properties) </td>
      <td>发送进入任务日志</td>
      <td>ldp_task_begin、ldp_task_name</td>
   </tr>
   <tr>
      <td>sendTaskCompleteInfo(String userID, String taskName, Map<String, String> properties) </td>
      <td>发送完成任务日志</td>
      <td>ldp_task_complete、ldp_task_name</td>
   </tr>
   <tr>
      <td>sendTaskFailInfo(String userID, String taskName, Map<String, String> properties) </td>
      <td>发送任务失败日志</td>
      <td>ldp_task_fail、ldp_task_name</td>
   </tr>
   <tr>
      <td>sendGetItemInfo(String userID, String itemName, Map<String, String> properties)</td>
      <td>发送获取道具日志</td>
      <td>ldp_item_get、ldp_item_name</td>
   </tr>
   <tr>
      <td>sendBuyItemInfo(String userID, String itemName, Map<String, String> properties)</td>
      <td>发送购买道具日志</td>
      <td>ldp_item_buy、ldp_item_name</td>
   </tr>
   <tr>
      <td>sendConsumeItemInfo(String userID, String itemName, Map<String, String> properties) </td>
      <td>发送消耗道具日志</td>
      <td>ldp_item_consume、ldp_item_name</td>
   </tr>
   <tr>
      <td>sendGainCoinInfo(String userID, String coinType, long gain, long total, String reason, Map<String, String> properties) </td>
      <td>发送获得金币日志</td>
      <td>ldp_coin_gain、ldp_coin_type、gain、total、reason</td>
   </tr>
   <tr>
      <td>sendConsumeCoinInfo(String userID, String coinType, long use, long total, String reason, Map<String, String> properties)</td>
      <td>发送消耗金币日志</td>
      <td>ldp_coin_consume、ldp_coin_type、consume、total、reason</td>
   </tr>
   <tr>
      <td>sendDeviceInfo(String userID, Map<String, String> properties) </td>
      <td>发送设备信息日志</td>
      <td>ldp_device_info、ldp_os_type、ldp_connection_status、ldp_device_name、ldp_imei、ldp_os_version、ldp_operator、ldp_screen</td>
   </tr>
   <tr>
      <td>sendCurrencyPaymentInfo(String userID, String orderID, String iapID, String amount, String currencyType, String paymentType, Map<String, String> properties) </td>
      <td>发送支付信息日志</td>
      <td>ldp_currency_payment、ldp_order_id、ldp_iap_id、ldp_amount、ldp_currency_type、ldp_payment_type</td>
   </tr>
   <tr>
      <td>sendCustomizedInfo(String userID, String logtype, Map<String, String> properties)</td>
      <td>发送自定义日志</td>
      <td>无</td>
   </tr>
   <tr>
      <td>sendCustomizedFunnel(String userID, String funnelType, String stepName, String stepStatus, String description, Map<String, String> properties)</td>
      <td>发送漏斗日志</td>
      <td>ldp_step_name、ldp_step_status、ldp_desc</td>
   </tr>
   <tr>
      <td>sendAppList(String userID)</td>
      <td>发送设备应用日志</td>
      <td>ldp_apps、ldp_user_apps</td>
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
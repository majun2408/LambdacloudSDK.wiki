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

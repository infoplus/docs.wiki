用于集成企业内其他系统的任务，统一呈现于任务中心  
* 目前支持的集成API为InfoPlusAPI中[Task API](InfoPlusAPI#2x-task-api)的：
  * 2.1：可办
  * 2.3：待办
  * 2.4：进行中
  * 2.5：已完成
  * 2.6：进行中 + 已完成 
  * 8.5: 统计用户待办情况，用于发送提醒。2021/09新增 
* 需要集成进来的业务系统需要提供以上4个接口中的1个或多个，业务系统实现的接口返回格式需要和InfoPlusAPI中的格式一致，即可办返回App，待办返回Task，在办和已完成返回Process。
* TaskIntegrationAPI向其他系统转发以上四个接口的请求时会附带以下参数

| Parameter | Description | 
|----------:|:---------------|
| userId   |  用户账号
| userCode |  用户学工号
| occupy   |  用户的岗位信息，格式为院系:岗位:学工号，多个岗位信息之间逗号分隔
| locale   |  语言(zh,en等等)

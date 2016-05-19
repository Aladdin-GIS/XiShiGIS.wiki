此文档为WEBAPI说明文档。

***

作为前后台开发人员开发系统功能的依据，请保证版本最新。

**1、获得数据字典的记录**    

请求地址: Param/GetParam?

请求方式: post  

输入：   

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| type | string | 参数类别 | null |  

输出：  

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| total | int | 记录总数 |  |  
| rows | object | 数据 |  |  
| msg | string | 信息 |  |  
| success | bool | 成功/失败 |  |  
| code | int | 代码 | 200 |      

**2、获得街道社区数据**    

请求地址: GridArea/GetAllByPID  

请求方式: get  

输入：   

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| pid | int | 辖区父ID | 0 |  

输出：  

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| total | int | 记录总数 |  |  
| rows | object | 数据 |  |  
| msg | string | 信息 |  |  
| success | bool | 成功/失败 |  |  
| code | int | 代码 | 200 |  


===
解释说明：  
rows：> 数据根据MODEL类型的数据命名


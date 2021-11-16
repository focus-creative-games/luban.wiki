### excel格式相关完整文档
[excel格式介绍](https://github.com/focus-creative-games/luban/blob/main/docs/data_excel.md) 。
其中一些文档已经过时，请以主页为准

### 如何创建一个普通的xlsx 配置表
- 假设你要创建的配置为装备表.
- 在MyConfigs/Datas 目录下创建 equip.xlsx（实践中推荐按模块创建子目录，在模块目录创建配置，便于维护管理）, 其内容如下

| ## | id | name | attr |
| - | - | - | - |
| ##type |int|string|int|
| | 1 | equip1 | 10|
| | 2 | equip2 | 15|

- 在 MyConfigs/Datas/__tables__.xlsx 里新增一行。 有些不相关列被忽略了

|##|full_name|value_type|define_from_excel|input|...|
|-|-|-|-|-|-|
||demo.TbItem|Item|true|物品表.xlsx|

- 至此，完成添加新表工具。 运行 check.bat 检查是否成功生成！
### excel 标题头行的介绍
- A1 单元格必须是 ## 或者 ##column(表示纵表)。
- 第1列单元格为 ##type 表示这行是 类型定义行
- 第1列单元格以##**开头** 表示这是注释行，如果有多个##行，默认以第一个行作为代码中字段的注释，你可以通过##comment 显式指定某行为代码注释行。
- 填写多级字段名行时，以##+或##var或##field 表示这是次级字段行


<table border="1">

<tr align="center">
  <td>##</td>
  <td>id</td>
  <td>name</td>
  <td colspan="6">stages</td>
</tr>
<tr align="center">
  <td>##+</td>
  <td/>
  <td/>
  <td>id</td>
  <td>name</td>
  <td>desc</td>
  <td>location</td>
  <td>item_id</td>
  <td>num</td>
</tr>
<tr align="center">
  <td>##type</td>
  <td>int</td>
  <td>string</td>
  <td colspan="6">list,Stage</td>
</tr>
<tr align="center">
  <td>##</td>
  <td>id</td>
  <td>desc1</td>
  <td>desc1</td>
  <td>desc2</td>
  <td>desc3</td>
  <td>desc4</td>
  <td>desc5</td>
  <td>desc6</td>
</tr>
<tr align="center">
  <td>##comment</td>
  <td>id</td>
  <td>名字</td>
  <td>注释1</td>
  <td>desc2</td>
  <td>desc3</td>
  <td>desc4</td>
  <td>desc5</td>
  <td>desc6</td>
</tr>

<tr align="center">
<td/>
<td>1</td>
<td>task1</td>
<td>1</td><td>stage1</td><td>stage desc1</td><td>1,2,3</td><td>1001</td><td>1</td>
</tr>
<tr align="center">
<td/><td/><td/><td>2</td><td>stage2</td><td>stage desc2</td><td>1,2,3</td><td>1001</td><td>1</td>
</tr>
<tr align="center">
<td/><td/><td/><td>3</td><td>stage3</td><td>stage desc3</td><td>1,2,3</td><td>1002</td><td>1</td>
</tr>
<tr align="center">
<td/><td>2</td>
<td>task2</td>
<td>1</td><td>stage1</td><td>stage desc1</td><td>1,2,3</td><td>1001</td><td>1</td>
</tr>
<tr align="center">
<td/><td/><td/><td>2</td><td>stage2</td><td>stage desc2</td><td>1,2,3</td><td>1002</td><td>1</td>
</tr>

</table>


### 当数据文件为xlsx文件时，luban会读入第一个sheet还是所有sheet？

读入所有sheet，但是会忽略那些A1单元格内容不是##开头的sheet。

### 策划想在xlsx中有一个非数据的sheet，该怎么做呢

只要该sheet的A1单元格不以##开头即可。

### 想注释掉某一列，该如何做
将列名取空，或者 #xxxx, \_\_xxxx 这样的名称。

### 想注释掉某一行记录，该如何做
将该行第一个单元格填以##即可。

### 有些配置只想开发期内部测试用，正式发布时不导出，该如何做？
luban支持数据tag的概念。 excel第一列为tag。
- 当tag为##时忽略这个行
- 当tag为xxx时，如果Luban.Client 命令行中使用 --export_exclude_tags xxx，则不会导出该记录

**允许过滤多个tag**。如 --export_exclude_tags dev,test 。不导出带有dev和test标签的数据。

示例如下：

| ##  | id | name |  |
| - | - | - | - |
| ##type | int | string |  |
| ## | id | desc1| 注释 |
| | 1 | item1 | 永远导出 |
|##| 2 | item2 | 永远不导出 |
|test| 4 | item4 | --export_exclude_tags test 时不导出 |
|TEST| 5 | item5 | --export_exclude_tags test 时不导出 |
|dev |6 | item6 | --export_exclude_tags dev 时不导出 |
| | 7|item7| 永远导出 |

### 支持将 配置文件放到 %INPUT_DATA_DIR% 的子目录吗？
支持。 可以任意组织文件位置，只需要它们都在 %INPUT_DATA_DIR% 目录下即可。 取配置表的input值为 <path/to/your/xlsx>即可，例如input="test/item/item.xlsx"。

### 配置表的数据可以只来自某个sheet吗？
可以。 只需要取input的值为<sheet名>@<xlsx文件> 即可。

### 策划希望将几个表的数据，每个占一个sheet，都放到一个xlsx中，支持这种方式吗?

支持。 只需要取input的值为<sheet名>@<xlsx文件> 即可。例如表 demo.TbDemo1的input为 sheet1@demo.xlsx, dbdb.TbDemo2的input为sheet2@demo.xlsx。
这样两个表的数据都放到一个xlsx文件中了。

如果你的xlsx文件在子目录下，比如 test/item/item.xlsx。 则sheet地址的写法为 sheet@test/item/item.xlsx。

你甚至可以同时来自多个sheet，只要在input中用逗号分割来即可。

### 策划希望将一个表的数据拆分为多个xlsx，如何操作？

只要input中填入这几个xlsx文件，以逗号分割即可。例如 demo.TbDemo的input="demo1.xlsx,demo2.xlsx"。

### 有些字段只想导给服务器或客户端，如何操作？

如果在 \_\_beans__.xlsx 中定义bean，格式如下

|##|full_name|sep|comment| field.name |fields.type|field.group|...|
|-|-|-|-|-|-|-|-|
||DemoGroup|||id|int|||
|||||x1|int|||
|||||x2|int|c||
|||||x3|int|s||
|||||x4|int|c,s||

如果直接在数据表里定义的bean结构，格式如下

|##|id|x1|x2&group=c|x3&group=s|x4&group=c,s|
|-|-|-|-|-|-|
|##type|int|int|int|int|int|
|| 1|2|2|2|2|

当 -s client 时， id、x1、x2、x4字段导出。
当 -s server 时， id、x1、x3、x4字段导出。

### 有些表只想导出给服务器或者客户端，如何操作

|## | full_name| value_type| input| group | ... |
| - | - | - | -| - | - |
| | TbDemoGroup_C| DemoGroup| test/demo_group1.xlsx |c||
||TbDemoGroup_CS|DemoGroup|test/demo_group2.xlsx|c,s||
||TbDemoGroup_E|DemoGroup|test/demo_group3.xlsx|e||

Luban.Client使用 -s client 参数时，只导出TbDemoGroup_C和TbDemoGroup_CS表，而TbDemoGroup_E表不会导出。

### csv 支持非GKB或非UTF-8 编码吗
支持。 luban会智能猜测出它的编码，正确处理。

### 单元格可以不填，自动取字段类型的默认值吗？
可以。 除了枚举、bean以外的数据，都可以留空。自动取默认值。注意非空字段的默认值是初始值，可空变量的默认值为null。例如int默认值是0，但int?的默认值是null。

## 单元格可以取非0默认值吗？
可以。在字段名上加上 xxx&default=value，则所有留空的单元格都会自动取value。如下图，id=2的记录，count=10,desc=haha。

|##|id| count&default=10 | desc&default=haha|
|-|-|-| - |
|##type|int|int|string|
|| 1|1|abc|
||2|||



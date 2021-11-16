### 详细文档
- [json](https://github.com/focus-creative-games/luban/blob/main/docs/data_json.md)
- [lua](https://github.com/focus-creative-games/luban/blob/main/docs/data_lua.md)
- [xml](https://github.com/focus-creative-games/luban/blob/main/docs/data_xml.md)
- [yaml](https://github.com/focus-creative-games/luban/blob/main/docs/data_yaml.md)

### 我想每个json保存一个记录，文件太多，在input中指定很麻烦，怎么解决？
使用 目录数据源。 把所有json文件放到一个目录下（可以是目录树），将input设为该目录。luban会自动遍历整个目录树，将每个文件当作
一个记录读入。 详细参见[json](https://github.com/focus-creative-games/luban/blob/main/docs/data_json.md)

### 一个json文件可以包含多个记录吗？
可以。但必须在数据源中以 *@xxx.json形式指定。详细参见[json](https://github.com/focus-creative-games/luban/blob/main/docs/data_json.md)
### 记录可以来自json文件的某个深层次字段吗？
可以。分两种情况：
- 从字段中读入一个记录，则以 a.b.c@xx.json的形式指定
- 从字段中读入记录列表，则以 *a.b.c@xx.json的形式指定

详细参见[json](https://github.com/focus-creative-games/luban/blob/main/docs/data_json.md)

### 可以像xlsx那样，将多个表的数据都放到一个json文件中吗？
可以。 与excel数据源类似，只要每个表用 field@xx.json或者 *field@xx.json的形式指定即可。
详细参见[json](https://github.com/focus-creative-games/luban/blob/main/docs/data_json.md)

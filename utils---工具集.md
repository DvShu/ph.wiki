## 后端工具
### `file` 文件操作类工具
1. `readJSON<T>(filepath: string): Promise<T>`

将文件内容读取为 `JSON` 格式数据, 如果文件不存在则会报错

2. `write(file: string, data: any, opts?: { json: boolean; format: boolean }): Promsie<Void>` 

将数据写入文件, 其中 `data` 可以是 `object`、`string`、`list` 类型, 如果是 `string` 类型的会直接写入文件; 否则会根据 `opts` 的参数将数据转换为格式化后的 `JSON` 数据然后再写入文件。 

    * `opts.json`: 是否写入 `JSON` 格式的数据，写入数据时对数据进行 `JSON` 格式化，默认：`true`
    * `opts.format`: 是否在写入 `json` 数据时，将 `JSON` 数据格式化 2 个空格写入, 默认: `true`

例如:
```javascript
// 将 json 数据写入文件
const pkg = { name: '', version: '0.0.1' }
await write('package.json', pkg)
```
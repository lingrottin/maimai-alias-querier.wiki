# 查询别名
## 获取别名列表
发送:  
```http
GET /api/query/alias
```
返回
* Alias 对象数组  

## 获取别名个数
发送
```http
GET /api/query/alias/length
```
返回
* Length 对象  

## 使用别名查询
发送
```http
POST /api/query/alias/alias

{ "alias": "要查询的别名" }
```
返回
* Alias 对象数组  

## 使用 Index 查询
发送
```http
POST /api/query/alias/index

{ "index": 1 }
```
返回
* Alias 对象

# 查询提交
## 获取提交列表
发送
```http
GET /api/query/submit
```
返回
* Submit 对象数组  

## 获取提交个数
发送
```http
GET /api/query/submit/length
```
返回
* Length 对象  

## 使用 Index 查询
发送
```http
POST /api/query/submit/index

{ "index": 1 }
```
返回
* Submit 对象  

# 审核提交
## 通过提交
发送
```http
POST /api/review/accept

{ "index": 1, "token": "A Little Token" }
```
- 其中
  - index: 要操作的提交在列表里的位置
  - token: 审核令牌  

返回
- Success 对象  


## 拒绝提交
发送
```http
POST /api/review/reject

{ "index": 1, "token": "A Little Token" }
```
返回
- Success 对象  

# 对象列表
以下格式应按照 TypeScript 的类型定义值理解。
~~（是的我把代码直接复制过来~~

## Alias
格式
```typescript
{ title: string, alias: string[] }
```
- 其中
  - title: 数据代表的歌曲的标题
  - alias: 标题对应的别名列表  

## Submit
格式
```typescript
{
    status: 'open' | 'rejected' | 'accepted',
    title: string,
    alias: string,
    exist: boolean,
    aliasIndex: number,
    time: string
}
```
- 其中
  - status: 该提交的状态
  - open: 等待审核
  - rejected: 被拒绝
  - accepted: 被同意
  - title: 提交对应的标题
  - alias: 提交的别名
  - exist: 提交对应的歌曲是否在已有别名库中
  - aliasIndex: 
    - 如果在已有库中，这是别名库中对应的索引
    - 如果不在，这是 -1  

## Length
格式
```typescript
{ type:'submit'|'alias', length:number }
```
- 其中
  - type: 长度对应的数据类型
  - length: 返回的数据长度

## Success
格式
```typescript
{ success: boolean }
```
- 其中
  - true: 操作成功
  - false: 令牌错误（会和 403 Forbidden 同时出现）

## ApiError
格式
```typescript
{ error: string }
```
- 其中
  - error: 错误信息
- 会出现在
  - 400 Bad Request
  - 403 Forbidden
  - 404 File or resource not found
  - 500 Internal server error
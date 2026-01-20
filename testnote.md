# Python 基础语法

## 1️⃣ 数据结构

### 1. 列表 List

- **特点**：有序、可修改、允许重复
- **常用操作**：

```python
my_list = [1, 2, 3]
my_list.append(5)       # 添加元素
my_list.remove(3)       # 删除第一个出现的3
print(my_list[0])       # 访问第一个元素
print(len(my_list))     # 长度
```

- **测试应用**：存储顺序敏感的数据，比如批量测试用例列表

------

### 2. 元组 Tuple

- **特点**：有序、不可修改
- **示例**：

```python
my_tuple = (10, 20, 30)
print(my_tuple[1])  # 输出 20
```

- **测试应用**：存储固定配置，比如接口参数模板

------

### 3. 字典 Dict

- **特点**：键值对存储、可修改、查找快
- **示例**：

```python
user_info = {"name": "Alice", "age": 25}
user_info["email"] = "alice@example.com"  # 添加或修改
print(user_info["name"])                  # 获取值
del user_info["age"]                      # 删除
```

- **测试应用**：存储映射关系，比如接口返回字段、用户名对应密码

------

### 4. 集合 Set

- **特点**：无序、不重复、可修改
- **示例**：

```python
my_set = {1, 2, 3, 3}
print(my_set)  # 输出 {1, 2, 3} 自动去重

my_set.add(4)
my_set.remove(2)
print(3 in my_set)  # 判断是否存在
```

- **测试应用**：去重、快速判断元素是否存在，比如测试环境标签

------

### 5. 数据结构总结表

| 数据结构      | 特点                                       | 适合场景                                     |
| ------------- | ------------------------------------------ | -------------------------------------------- |
| 列表（list）  | 有序、可修改、可以重复                     | 存储顺序敏感的数据，比如测试用例列表         |
| 元组（tuple） | 有序、不可修改                             | 存储固定配置，比如接口参数模板               |
| 字典（dict）  | 无序（Python3.7+有序）、键值对存储、可修改 | 存储映射关系，比如用户名对应密码             |
| 集合（set）   | 无序、不重复                               | 去重、快速判断元素是否存在，比如测试环境标签 |

> **语法区分**：列表 `[]`、元组 `()`、字典/集合 `{}`

------

## 2️⃣ 条件判断

```python
if 条件1:
    # 条件1成立执行
elif 条件2:
    # 条件2成立执行
else:
    # 都不成立执行
```

- `elif` 可以多个，`else` 只能有一个
- 条件返回值只要是布尔值即可
- Python 用 **缩进 4 个空格** 表示代码块，不用 `{}`
- **测试应用**：处理接口返回状态码、不同分支逻辑

------

## 3️⃣ 循环语法

### for 循环

```python
for 变量 in 可迭代对象:  # 可迭代对象：列表、元组、字典、字符串、range
    # 循环体
```

- 遍历字典：`user.items()` 返回键值对
- **测试应用**：批量验证接口返回字段或多条测试数据

### while 循环

```python
while 条件:
    # 循环体
```

### 循环 else

```python
for i in range(5):
    print(i)
else:
    print("循环正常结束")
```

- 循环正常结束时执行 `else`
- **测试应用**：循环结束后统计或打印测试结果

------

## 4️⃣ 函数

```python
def 函数名(参数):
    # 函数体
    return 返回值
```

- **函数用途**：封装逻辑、返回结果
- **测试应用**：测试函数返回值，结合 assert 验证结果

------

## 5️⃣ 断言 Assert

- **用途**：验证条件是否成立
- 条件为 True → 程序继续
- 条件为 False → 抛出异常并停止运行

```python
assert 条件, "条件不成立的提示信息"
```

- **示例**：

```python
a, b, expected = 2, 3, 5
result = a + b
assert result == expected, f"测试失败: add({a}, {b}) = {result}, 期望 {expected}"
```

- **f-string** 可以动态输出变量信息，便于调试
- **测试应用**：接口返回字段验证、函数返回值验证、批量测试

------

## 6️⃣ JSON

- **JSON** = 字符串格式的数据交换标准
- **特点**：轻量、可读、键值对 + 数组
- **Python 对应**：
  - JSON 对象 `{}` → dict
  - JSON 数组 `[]` → list
  - JSON 字符串 `"..."` → str
  - JSON 数字 `123` → int/float
  - JSON 布尔 `true/false` → True/False
  - JSON 空值 `null` → None

```python
import json

json_str = '{"status":200,"msg":"success"}'
response = json.loads(json_str)  # 转成 Python dict
assert response["status"] == 200
```

- **测试应用**：接口返回值解析和断言

------

## 7️⃣ f-string 格式化字符串

- **语法**：`f"文本 {变量} 文本"`
- 可以嵌入变量、表达式、函数调用

```python
name = "Alice"
print(f"姓名: {name}")  # 输出：姓名: Alice

a, b = 2, 3
print(f"{a} + {b} = {a+b}")  # 输出：2 + 3 = 5
```

- **结合 assert**：

```python
assert a+b == 5, f"测试失败: {a} + {b} = {a+b}, 期望 5"
```

------

# 接口测试笔记 

## 一、为什么要做接口测试？

### 1️⃣ 前后端分离是核心原因

- 前端：负责页面展示（Vue / React / 小程序）
- 后端：只提供 **API 接口**
- 前端和后端 **通过接口通信**

> **接口一旦出问题**：
>
> - 页面可能打不开
> - 数据不对
> - 功能直接不可用

**接口测试 = 前端和后端之间的质量防线**

------

### 2️⃣ 安全性考虑

接口是系统的“入口”，直接面对：

- 未登录访问
- 非法参数
- 越权操作
- 重放攻击

**接口测试验证**：

- 是否必须登录
- token 是否校验
- 权限是否隔离
- 参数是否被篡改

------

## 二、接口测试测什么？

### 1️⃣ 硬件接口（了解）

- USB / 串口 / 蓝牙 / 网口
- 例子：U盘 ↔ 电脑

⚠️ 测试岗一般**不重点考察**

### 2️⃣ 软件接口（重点）

- Web 项目 API
- 微服务接口
- 第三方接口（短信、支付）

例子：

- 登录接口
- 下单接口
- 查询用户信息接口

------

## 三、JMeter 测试工具

- **JMeter** = 接口测试 + 性能测试工具

### 流程 & 组件对应关系

| 步骤 | 流程说明     | JMeter 组件                    | 实际作用               |
| ---- | ------------ | ------------------------------ | ---------------------- |
| 1️⃣    | 定义测试计划 | 测试计划（Test Plan）          | 整体测试方案           |
| 2️⃣    | 模拟用户     | 线程组（Thread Group）         | 模拟并发用户           |
| 3️⃣    | 公共配置     | 配置元件（Config Element）     | 公共域名、端口、Header |
| 4️⃣    | 请求前准备   | 前置处理器（PreProcessor）     | 生成参数、token        |
| 5️⃣    | 控制顺序     | 逻辑控制器（Logic Controller） | if / for / 顺序        |
| 6️⃣    | 控制节奏     | 定时器（Timer）                | 请求间隔               |
| 7️⃣    | 发送请求     | 取样器（Sampler）              | 真正发接口             |
| 8️⃣    | 结果处理     | 后置处理器（PostProcessor）    | 提取返回值             |
| 9️⃣    | 结果校验     | 断言（Assertion）              | 判断是否成功           |
| 🔟    | 查看结果     | 监听器（Listener）             | 查看日志、报表         |

------

## 四、JMeter 作用域

- ✅ 作用于父组件
- ✅ 作用于平级兄弟组件
- ✅ 作用于平级兄弟的子组件

**实战原则**：

- 只想作用于某一个请求 → 放在该请求下
- 想让多个请求共用 → 放在公共父节点下

------

## 五、接口请求基础

### 请求方式

- GET：查询
- POST：新增
- PUT：修改
- DELETE：删除

### 请求路径示例

```
https://api.xxx.com/user/login
```

### 请求参数类型

#### 查询字符串参数（Query）

```
/user/info?id=1&name=tom
```

#### JSON 参数（Body）

```json
{
  "username": "admin",
  "password": "123456"
}
```

#### 文件参数

- 文件上传用 Multipart / Form-data

### 请求头（Header）

- Accept
- Content-Type
- Cookie
- Authorization

------

## 六、权限控制 & 接口关联

### 接口关联示例

1. 登录接口返回 token
2. 下一个接口需要使用该 token

```text
登录 → 获取 token → 访问业务接口
```

### Access Token 特点

- 每次登录可能不同
- 不能写死
- 需要动态提取 + 传递

------

### JSONPath 提取

- **后置处理器**：JSON Extractor

```json
{
  "access": {
    "token": "abc123"
  }
}
```

- JSONPath 表达式：

```
$.access.token
```

- 变量名：token
- 使用：

```
Authorization: Bearer ${token}
```

------

### 正则表达式提取

- 适用于文本 / HTML

返回示例：

```
token=abc123xyz
```

正则表达式：

```regex
token=(.+?)
```

- 变量名：token
- 使用：`${token}`

------

## 接口测试笔记 

### 1️⃣ 多人协作

- 测试片段（Test Fragment）
  - 不能单独执行
  - 默认禁用
- 通过模块控制器（Module Controller）执行

| 控制器类型     | 用途                       |
| -------------- | -------------------------- |
| Include 控制器 | 公共流程，由团队共享       |
| 模块控制器     | 个人流程，自己负责部分用例 |

------

### 2️⃣ 基础概念

- 断言（Assertion）：自动判断接口返回是否符合预期
- 查看结果树：检查请求细节
- Cookie 管理器：自动存储 & 传递 Cookie
- 调试接口：结果树 + 调试取样器

------

### 3️⃣ 请求方法示例

#### GET

```python
import requests
url = "https://httpbin.org/get"
params = {"user": "admin", "id": 123}
headers = {"Accept": "application/json"}

response = requests.get(url, params=params, headers=headers, timeout=5)
print(response.status_code)
print(response.url)
print(response.json())
```

#### POST

```python
url = "https://httpbin.org/post"
data = {"username":"admin","password":"123456"}
headers = {"Content-Type":"application/x-www-form-urlencoded"}

response = requests.post(url, data=data, headers=headers)
print(response.status_code)
print(response.json())
```

#### PUT

```python
url = "https://httpbin.org/put"
json_data = {"username":"admin", "password":"654321"}
headers = {"Content-Type":"application/json", "Accept":"application/json"}

response = requests.put(url, json=json_data, headers=headers)
print(response.status_code)
print(response.json())
```

#### DELETE

```python
url = "https://httpbin.org/delete"
params = {"id": 123}
headers = {"Authorization":"Bearer abc123"}

response = requests.delete(url, params=params, headers=headers)
print(response.status_code)
print(response.json())
```

------

### 4️⃣ 数据传递方式总结

| 数据类型  | 传递方式 |
| --------- | -------- |
| 表格数据  | data     |
| 查询参数  | params   |
| JSON 格式 | json     |
| 文件上传  | files    |
| 请求头    | headers  |
| Cookie    | cookies  |

------

### 5️⃣ Session 会话

```python
import requests
session = requests.Session()
session.post("https://httpbin.org/post", data={"user":"admin","password":"123456"})
response = session.get("https://httpbin.org/get")
print(response.json())
```

- 作用：保持多次请求状态（登录、Cookie、token）


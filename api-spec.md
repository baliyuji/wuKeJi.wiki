## 规范
#### 命名
- **查询使用GET；增删改使用POST**
- **全小写。如果需要，使用"_"做为连接符**
- **目录结构： /[子系统/]资源/子资源/操作，例如/collect/order/create**
- 目前零担的子系统：admin | merchant_web | merchant_api | ticket | collector | finance | collection
- “几乎相同”的接口可能在不同的子系统出现多次，但仍然存在以下区别：会话、参数、安全检查。很多情况下，前台子系统接口是对应运营后台子系统接口的受限版
- **操作：list（可选的分页参数和条件参数）、create、update、delete、detail、enable|disable**
- **业务上的不同的操作需要显式指定，例如整车单的create、depart、arrive，或者支付单的pay和refund，不能共用update_status**

#### 参数及返回值
- **输入参数应精简，避免无用或冗余的参数，例如应该从会话取的身份信息、可以通过id可以获取的字段**
- **对于未定义的输入参数，后台应忽略，绝对不能插入到数据库**
- **返回字段类型应合理：字符串、数值、时间戳、布尔值**
- **返回字段可有一定程度的冗余，但不能有敏感信息（如密码）**
- 输入参数和返回字段无须和数据库字段一一对应，必要时需进行抽象和转换

#### 其他
- 后端不应处理展示逻辑，原则上格式化工作留给前端
- 前端不处理业务逻辑，例如POST提交的内容只应该由用户行为决定
- 接口基于资源和操作定义，而不是基于页面，不需要一个页面对应一个接口

## 示例
#### 运营后台 

**用户管理** 

- GET  /admin/merchant/user/list?merchantId=20
- POST /admin/merchant/user/create?merchantId=20&userPhone=13800138000&userName=测试&roleIds=1,2,3
- POST /admin/merchant/user/update?userId=123&userName=测试&roleIds=1,2,3
- POST /admin/merchant/user/delete?userId=123
- POST /admin/merchant/user/enable?userId=123
- POST /admin/merchant/user/disable?userId=123

**角色管理**
- GET  /admin/merchant/role/list?merchantId=20
- POST /admin/merchant/role/create?merchantId=20&name=测试角色&permissionIds=1,2,3
- POST /admin/merchant/role/update?roleId=20&name=测试角色[&permissionIds=1,2]
- POST /admin/merchant/role/delete?roleId=20

**权限管理**
- GET  /admin/merchant/permission/list?merchantId=20

---------------------------
#### 商户后台
**用户管理**
- GET  /merchant_web/merchant/user/list
- POST /merchant_web/merchant/user/create?userPhone=13800138000&userName=测试&roleIds=1,2,3
- POST /merchant_web/merchant/user/update?userId=123&userName=测试&roleIds=1,2,3

**角色管理**
- GET  /merchant_web/merchant/role/list

-----------------------------
#### 商户app
**用户管理**
- GET  /merchant_api/merchant/user/list
- POST /merchant_api/merchant/user/create?userPhone=13800138000&userName=测试&roleIds=1,2,3
- POST /merchant_api/merchant/user/update?userId=123&userName=测试&roleIds=1,2,3

**角色管理**
- GET  /merchant_api/merchant/role/list
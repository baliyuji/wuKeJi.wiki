# 查询 - 更新
### 业务场景

**场景1：ticket(orderId)**
```
record <== SELECT * FROM order_master WHERE id = orderId  
if ( record.orderStatus != PAID || record.ticketStatus !=  UNTICKETED ) {
  throw new XxxException();
}
UPDATE order_master SET ticket_status = TICKETED where id = orderId
INSERT INTO operation_log SET ......
```

**场景2：pay(userId, amount)**
```
oldBalance <== SELECT balance FROM user WHERE id = userId 
newBalance = oldBalance - amount;
if ( newBalance < 0 ){
  throw new XxxException();
}
UPDATE user SET balance = newBalance WHERE id = userId
INSERT INTO account_change SET user_id = userId, old_balance = oldBalance, new_balance=newBalance
```
### 解决方案

**解决方案1： SELECT FOR UPDATE**

**解决方案2： UPDATE WHERE**

1.ticket(orderId)
```
count <== UPDATE order_master SET ticket_status = TICKETED WHERE order_status == PAID AND ticket_status = UNTICKETED 
if ( count < 1 ) {
  throw new XxxException();
}
INSERT INTO operation_log set ......
```
2.pay(userId, amount)
```
count <== UPDATE user SET balance = balance - amount WHERE balance - amount >= 0  WHERE id = userId 
if ( count < 1 ) {
  throw new xxxExcetpion();
}
newBlance <== SELECT balance FROM user WHERE id = userId 
oldBlance = newBlance + amount;
INSERT INTO account_change SET user_id = userId, old_balance = oldBalance, new_balance=newBalance
```

**如何选择** 

**默认前端参数非法原则 /resource/update?uid=123&res_id=456**


# 查询 - 插入
### 业务场景
**场景1：createUser(userInfo)** 
```
record <== SELECT * FROM user where account = userInfo.phoneNumber 
if(record != null){
  throw new XxxException();
}
INSERT INTO user SET account = userInfo.phoneNumber, .......
```
**场景2： setConfig(configKey, configValue)** 
```
reord <== SELECT * FROM config WHERE key = configKey
if ( record != null ) {
  UPDATE config SET value = configValue WHERE key = configKey;  
}
else { 
  INSERT INTO config SET key = configKey, value = configValue;
}
```
**场景3： createOrder(orderInfo, merchantId)**
```
orderCount <== SELECT count(*) FROM order_master where create_date = '2019-04-11' and merchant_id = merchantId
seq = orderCount + 1 ;
orderCode = prefix + seq;
INSERT INTO order_master SET order_code = orderCode, ......
```

### 解决方案

**解决方案1：** 
* SELECT FOR UPDATE 
* SET TRANSACTION ISOLATION LEVEL REPEATABLE READ   @Transactional(isolation = Isolation.REPEATABLE_READ)

**解决方案2：**

1.存在时忽略：
```
count <== INSERT IGNORE INTO user SET account = phoneNumber
```  
2.存在时替换：
```
INSERT INTO config SET key = configKey, value = configValue ON DUPLICATE KEY UPDATE value = configValue
```
3.维护序列： 

```
INSERT INTO order_seq SET create_date = '2019-04-11' , merchant_id = merchantId, seq = 1 ON DUPLICATE KEY UPDATE seq = seq + 1
```
**order_seq**  UK(create_date, merchant_id)

create_date|merchant_id|seq
---|---|---
2019-04-11|1|3
2019-04-11|5|1

# 查询 - 删除
### 业务场景
```
merchantDelete(merchantId)
records <== SELECT * FROM order_master WHERE merchant_id = merchantId
if(records.size() > 0 ){
  throw new XxxException();
}
DELETE FROM merchant WHERE id = merchantId;
```
### 解决方案
**解决方案1**
* SELECT FOR UPDATE 
* SET TRANSACTION ISOLATION LEVEL REPEATABLE READ   @Transactional(isolation = Isolation.REPEATABLE_READ)



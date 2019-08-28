## java

### 命名

1. **包名全部由小写字母组成**

2. **类名使用UpperCamelCase风格，除DAO、VO等**

        正例：OrderMaster、HttpClient
        反例：orderSnapshot

3. **方法名、参数名、成员变量、局部变量都统一使用lowerCamelCase风格**

        正例：getSign()
        反例：setMch_id()、tk_success_count

4. **常量、枚举成员命名全部大写，单词间用下划线隔开**

        正例：MAX_SIZE

5. **禁止使用汉语拼音、拼音简写命名**

        反例：heji、yf_sjyfze、caiwu、cw

6. **POJO类中布尔类型的变量都不要加`is`前缀**

        正例：deleted
        反例：isDelete

7. **禁止使用不规范的缩写，方法内局部变量除外**

        正例：message、condition
        反例：msg、cond

8. **properties配置文件中key全部使用小写字母或数字，使用`.`分割名空间，单词中间使用`-`分割**

        正例：aliyun.sms.access-key-id
        反例：companyCode、SSFJ

### 格式

~~1. 文件编码必须使用utf-8，并使用UNIX换行符~~

~~2. 使用4空格缩进；连续空行禁止超过2行~~

~~3. idea使用统一格式化设置~~

~~4. eclipse将列宽调整为120后格式化~~

**idea使用统一格式文件** [hlvan.xml](http://gitlab.hlvan.cn/java/sample/blob/master/hlvan.xml)

### 编程

1. **禁止使用过时的类和方法**

        反例：java.util.Date.toLocaleString()

2. **禁止第三方服务库中任何类、方法、常量等再与之业务无关的地方被使用**

        反例：com.vizhuo.utils.DateUtil、cn.hl.hm.util.chinapay.Constant#TIME_START_SET

3. POJO内禁止定义任何默认值，禁止getter/setter方法添加逻辑

        反例：
        public void setUpdatetime(String updatetime) {
            this.updatetime = updatetime == null ? null : updatetime.trim();
        }

4. **实现`java.io.Serializable`接口时注意添加`serialVersionUID`**

5. 使用`java.lang.StringBuilder`拼接字符串

6. 正确使用泛型

        正例：List<String> l = new ArrayList<>();
        反例：List<String> fl=new ArrayList<String>();

        正例：cn.hl.hm.util.BeanPicUtil#modifyUrl
        反例：cn.hl.hm.util.ExcelUtils#listToExcel

7. 优化if-else结果减少嵌套

        反例：cn.hl.hm.util.picRZ.IdCard#getIdNumByPic

8. 接口类中的方法和属性不要加任何修饰符号，如`public`

9. Service直接定义实现类而不是先定义接口再实现

        反例：BillServiceImpl implements BillService

10. 使用成熟类库而不是自己实现，优先使用jdk标准库实现

        反例：cn.hl.hm.util.DateUtils
        正例：org.apache.commons.lang3.time.DateFormatUtils

11. 使用相应类库处理不同格式的文本数据，不要在代码中自行拼接字符串

        反例：cn.hl.hm.util.picRZ.IdCard#getIdNumByPic

12. **禁止将与生产无关的代码放入src/main目录中**

13. **禁止使用`float`、`double`进行精确的数学计算，尤其涉及到钱的地方，使用`BigDecimal`或将值转换为整型计算**

        反例：cn.hl.hm.controller.StatisticeController#ticketorStatistics

14. **使用lombok生成的getter/setter**

### 注释

1. **使用单行注释而不是多行注释**

2. 不要写无用Javadoc

        反例：BillController.regist()

3. 删除无用的代码，而不是注释掉

        反例：cn.hl.hm.controller.OrderController

4. 不要写无用的注释

### 日志

1. **使用slf4j处理日志，禁止使用`Exception.printStackTrace()`、`System.err`或`System.out`输出日志**

    ```java
    private Logger logger = LoggerFactory.getLogger(getClass());
    ```

        反例：cn.hl.hm.util.FileUtil#delFile
        正例：cn.hl.hm.controller.PackUpController#hmPackNew

2. **正确使用日志级别**
    - 使用`error`打印错误日志，当有异常发生时需要包含异常栈
    - 使用`warn`打印需注意但不影响正常业务的信息
    - 使用`info`打印需要留存的信息
    - 使用`debug`打印有帮助的调试信息，生产环境一般不保留这里信息

3. **只在需要处理异常时才捕获异常，捕获异常的范围、次序要得当**

4. **禁止使用异常进行流程控制**

    反例：
    ``` java
    try {
        dsl.selectFrom(ORDER_MASTER).where(ORDER_MASTER.ID.eq(orderId)).and(ORDER_MASTER.FLAG.eq("0")).fetchSingle();
    } catch (Exception e) {
        return fail().message("订单号非法");
    }
    ```
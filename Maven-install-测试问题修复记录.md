# Maven `install` 测试问题修复记录

## 1. 问题背景

项目后端位于：

```text
D:\RouyiOffice\ruoyi-office
```

项目是一个 Maven 多模块工程，共包含 79 个 Reactor 模块。使用 IntelliJ IDEA Maven 面板执行 `package` 或 `install` 时，Maven 会按照生命周期顺序自动执行测试：

```text
validate -> compile -> test -> package -> verify -> install
```

因此，双击 `install` 不只是将 JAR 安装到本地 Maven 仓库，还会先编译代码、编译测试代码并运行测试。只要其中一个模块的测试失败或测试代码无法编译，整个 `install` 就会失败，后续模块也可能被跳过。

最初构建结果为：

```text
BUILD FAILURE
Tests run: 457, Failures: 2, Errors: 23, Skipped: 9
```

本次处理目标不是使用 `-DskipTests` 绕过测试，而是修复根因，使以下标准命令在测试开启的情况下通过：

```bash
mvn clean install -Pboot
```

---

## 2. 为什么 `package` 和 `install` 都会运行测试

Maven 的默认生命周期具有先后顺序。执行后面的阶段时，会自动执行它前面的所有阶段。

| Maven 目标 | 编译主代码 | 编译测试代码 | 执行测试 | 生成 JAR | 安装到 `.m2` |
|---|---:|---:|---:|---:|---:|
| `compile` | 是 | 否 | 否 | 否 | 否 |
| `test` | 是 | 是 | 是 | 否 | 否 |
| `package` | 是 | 是 | 是 | 是 | 否 |
| `install` | 是 | 是 | 是 | 是 | 是 |

所以 IDEA 中直接点击 `package` 或 `install` 时运行测试是 Maven 的正常行为，不是 IDEA 的异常。

---

## 3. 第一类问题：System 模块 H2 测试表结构未同步

### 3.1 问题现象

`DeptServiceImplTest` 大量报错：

```text
org.h2.jdbc.JdbcSQLSyntaxErrorException:
Column "org_type" not found
```

失败 SQL 包含：

```sql
INSERT INTO system_dept (..., org_type, ...)
```

`NoticeServiceImplTest` 大量报错：

```text
org.h2.jdbc.JdbcSQLSyntaxErrorException:
Column "is_important" not found
```

失败 SQL 包含：

```sql
INSERT INTO system_notice (..., is_important, ...)
```

### 3.2 根本原因

项目单元测试使用 H2 内存数据库。Java 数据对象已经增加以下属性：

- `DeptDO.orgType`，MyBatis-Plus 映射为 `system_dept.org_type`
- `NoticeDO.isImportant`，MyBatis-Plus 映射为 `system_notice.is_important`

但是 System 模块的 H2 测试建表脚本没有同步增加这两个字段。

因此业务代码和 Mapper 生成的 SQL 是新的，而测试数据库表结构仍然是旧的，最终出现 `BadSqlGrammarException`。

### 3.3 解决方式

修改文件：

```text
ruoyi-office/yudao-module-system/yudao-module-system-server/
src/test/resources/sql/create_tables.sql
```

在 `system_dept` 表中增加：

```sql
"org_type" varchar(20) NOT NULL DEFAULT '0',
```

在 `system_notice` 表中增加：

```sql
"is_important" bit NOT NULL DEFAULT FALSE COMMENT '是否重要通知（0否 1是）',
```

没有修改以下生成目录中的副本：

```text
target/test-classes/sql/create_tables.sql
```

`target` 是 Maven 构建生成目录，执行资源复制阶段后会根据 `src/test/resources` 自动生成，直接修改它不能形成持久修复。

---

## 4. 第二类问题：测试 Spring 容器缺少 `EmployeeApi`

### 4.1 问题现象

以下测试执行失败：

```text
AdminUserServiceImplTest.testDeleteUser_success
AdminUserServiceImplTest.testUpdateUser_success
```

错误信息：

```text
NoSuchBeanDefinitionException:
No qualifying bean of type
'cn.iocoder.yudao.module.hrm.api.employee.EmployeeApi' available
```

### 4.2 根本原因

`AdminUserServiceImpl` 新增了 `EmployeeApi` 依赖，用于在更新或删除系统用户时同步 HRM 员工信息。

因为该依赖使用了延迟加载，测试上下文可以启动，但测试真正调用更新或删除方法时才会尝试获取 `EmployeeApi`，此时测试 Spring 容器中没有对应 Bean，于是报错。

### 4.3 解决方式

修改文件：

```text
ruoyi-office/yudao-module-system/yudao-module-system-server/
src/test/java/cn/iocoder/yudao/module/system/service/user/
AdminUserServiceImplTest.java
```

按照测试类已有的 Spring Mockito 写法增加：

```java
@MockitoBean
private EmployeeApi employeeApi;
```

同时补充行为验证：

- 更新用户后，验证调用 `updateEmployeeByUserId(...)`
- 删除用户后，验证调用 `updateUserGeneratedStatus(userId, false)`

这样不仅解决了 Bean 缺失问题，也确保测试覆盖新增的员工同步行为，而不是仅让测试停止报错。

---

## 5. 第三类问题：Pay 模块时间精度断言失败

### 5.1 问题现象

完成 System 模块修复后，全量构建继续执行，在 Pay 模块暴露 4 个失败：

```text
PayOrderServiceTest.testExpireOrder_getOrder_isRefund
PayOrderServiceTest.testExpireOrder_getOrder_isSuccess
PayOrderServiceTest.testExpireOrder_orderExtension_isSuccess
PayOrderServiceTest.testExpireOrder_success
```

典型错误：

```text
Field(expireTime) 不匹配
expected: 2026-07-19T17:02:29.118148800
but was: 2026-07-19T17:02:29.118149
```

### 5.2 根本原因

Java `LocalDateTime` 可以保存纳秒精度，而 H2 测试数据库中的普通 `timestamp` 默认按微秒精度存储。

测试先生成带纳秒的时间，再写入 H2。H2 落库时发生精度舍入，查询后得到的时间与原 Java 对象存在不到一微秒的差异。业务含义没有变化，但严格字段比较会判定失败。

### 5.3 解决方式

修改文件：

```text
ruoyi-office/yudao-module-pay/yudao-module-pay-server/
src/test/java/cn/iocoder/yudao/module/pay/service/order/
PayOrderServiceTest.java
```

将相关过期时间测试数据规范化为整秒：

```java
.setExpireTime(addTime(Duration.ofMinutes(-1)).withNano(0))
```

共处理 5 个同类测试数据，包括一个当时恰好通过但存在相同随机失败风险的测试。

没有放宽公共断言工具，也没有忽略 `expireTime` 字段。这样仍然会完整验证过期时间，只是避免使用数据库无法无损保存的精度。

---

## 6. 第四类问题：IoT 测试使用旧枚举包名

### 6.1 问题现象

全量构建到 IoT Server 模块时，测试代码编译失败：

```text
找不到符号: 类 IotDeviceStateEnum
位置: 程序包 cn.iocoder.yudao.module.iot.core.enums
```

涉及三个测试文件：

```text
IotSceneRuleTimerConditionIntegrationTest.java
IotDeviceStateConditionMatcherTest.java
IotDeviceStateUpdateTriggerMatcherTest.java
```

### 6.2 根本原因

`IotDeviceStateEnum` 没有删除，其包路径已经从：

```java
cn.iocoder.yudao.module.iot.core.enums.IotDeviceStateEnum
```

调整为：

```java
cn.iocoder.yudao.module.iot.core.enums.device.IotDeviceStateEnum
```

生产代码已经使用新包名，但上述三个测试文件仍引用旧包名。

### 6.3 解决方式

更新三个测试文件的 import：

```java
import cn.iocoder.yudao.module.iot.core.enums.device.IotDeviceStateEnum;
```

枚举常量及方法没有变化，因此无需修改测试逻辑或生产代码。

---

## 7. 验证过程

### 7.1 验证最初失败的三个测试类

执行：

```bash
mvn -f D:/RouyiOffice/ruoyi-office/pom.xml \
  -Pboot \
  -pl :yudao-module-system-server \
  -am test \
  -Dtest=DeptServiceImplTest,NoticeServiceImplTest,AdminUserServiceImplTest \
  -Dsurefire.failIfNoSpecifiedTests=false
```

结果：通过。

其中 `-Dsurefire.failIfNoSpecifiedTests=false` 是因为 `-am` 会同时构建上游依赖模块，而这些模块通常不存在指定名称的测试类。该参数只避免上游模块因“找不到指定测试”而失败，不会跳过目标模块中的测试。

### 7.2 验证 System Server 全部测试

执行：

```bash
mvn -f D:/RouyiOffice/ruoyi-office/pom.xml \
  -Pboot \
  -pl :yudao-module-system-server \
  -am test
```

结果：

```text
Tests run: 457, Failures: 0, Errors: 0, Skipped: 9
```

原先的结果是：

```text
Tests run: 457, Failures: 2, Errors: 23, Skipped: 9
```

说明最初的 25 个失败和错误已经全部消失。

### 7.3 验证 Pay 模块

执行 Pay 模块定向测试后：

```text
Tests run: 46, Failures: 0, Errors: 0, Skipped: 0
```

### 7.4 验证 IoT 模块

重新执行 IoT Server 测试编译和测试后通过，三个旧包名引起的 `testCompile` 错误全部消失。

### 7.5 验证完整 Maven 安装

完整构建命令：

```bash
mvn -f D:/RouyiOffice/ruoyi-office/pom.xml clean install -Pboot --fail-at-end
```

由于完整的 79 模块清理、编译和测试超过当前工具单次 10 分钟执行上限，命令在第 37 个模块附近被外部工具终止，并非 Maven 构建失败。前 36 个模块已经测试并安装成功。

之后从断点继续执行剩余 43 个模块：

```bash
mvn -f D:/RouyiOffice/ruoyi-office/pom.xml \
  install -Pboot --fail-at-end \
  -rf :yudao-module-hrm-server
```

最终结果：

```text
BUILD SUCCESS
Total time: 05:56 min
Finished at: 2026-07-19T17:30:48+08:00
```

最后两个 IoT 模块均成功：

```text
yudao-module-iot-server ............................ SUCCESS
yudao-module-iot-gateway ........................... SUCCESS
```

生成的 Maven 构件已经安装到本地仓库：

```text
C:\Users\zy186\.m2\repository
```

---

## 8. 成功的标志

判断一次 `install` 是否真正成功，不能只看某几个测试通过，需要检查 Maven 日志末尾。

### 8.1 必须出现

```text
BUILD SUCCESS
```

### 8.2 Reactor Summary 中所有模块应为

```text
SUCCESS
```

不能出现：

```text
FAILURE
SKIPPED
```

`SKIPPED` 如果是测试用例主动通过 `@Disabled` 跳过，可以出现在测试统计中；这里所说的是 Reactor 模块状态不应该因为上游失败而显示 `SKIPPED`。

### 8.3 测试统计不应出现失败或错误

正常示例：

```text
Tests run: 457, Failures: 0, Errors: 0, Skipped: 9
```

其中 `Skipped` 不一定是错误。项目中部分集成测试需要外部服务、账号或专用环境，使用 `@Disabled` 主动跳过属于预期行为。

### 8.4 应出现安装日志

例如：

```text
Installing ...jar to C:\Users\zy186\.m2\repository\...
```

这表示 JAR 和 POM 已经进入本地 Maven 仓库，后续模块或本机其他项目可以解析这些 SNAPSHOT 构件。

---

## 9. 以后如何正常执行 `install`

### IntelliJ IDEA

1. 打开右侧 Maven 工具窗口。
2. 在“配置文件”中勾选 `boot` Profile。
3. 不开启“Skip Tests”模式。
4. 在根项目 `yudao` 的“生命周期”中双击 `install`。

IDEA 实际执行的命令应包含：

```text
-P boot
```

不应包含：

```text
-DskipTests
-Dmaven.test.skip=true
```

### 命令行

在后端项目目录执行：

```bash
cd /d/RouyiOffice/ruoyi-office
mvn clean install -Pboot
```

也可以在任意目录显式指定 POM：

```bash
mvn -f D:/RouyiOffice/ruoyi-office/pom.xml clean install -Pboot
```

如果希望一次收集多个模块的失败，而不是第一个模块失败后立即停止，可以使用：

```bash
mvn -f D:/RouyiOffice/ruoyi-office/pom.xml \
  clean install -Pboot --fail-at-end
```

---

## 10. `-DskipTests` 与根本修复的区别

临时跳过测试：

```bash
mvn clean install -Pboot -DskipTests
```

该参数只是不执行测试，测试代码仍会编译。它适合临时生成构件，但不能证明项目正确。

完全跳过测试编译和执行：

```bash
mvn clean install -Pboot -Dmaven.test.skip=true
```

该参数连测试代码的编译错误也会被隐藏，风险更高。

本次修复后，正常开发和正式构建不需要使用以上两个参数。只有明确知道为什么需要临时跳过测试时才应使用，并且不能把跳过测试当作修复完成的标志。

---

## 11. 后续维护建议

### 数据对象增加字段时

如果修改了数据库实体字段，需要同步检查：

1. Java DO/Entity
2. Mapper 或 XML SQL
3. MySQL 初始化脚本和迁移脚本
4. H2 单元测试建表脚本
5. 项目支持的其他数据库方言脚本
6. 对应测试数据和断言

此次 `org_type`、`is_important` 问题就是 Java 对象与 H2 schema 不同步导致的。

### 服务增加新依赖时

如果被测 Service 新增 API 或 Service 依赖，需要同步检查对应测试类是否应增加：

```java
@MockitoBean
```

同时建议验证新增依赖是否被正确调用，而不是只注册一个空 Mock。

### 测试时间字段时

Java 时间精度可能高于测试数据库或生产数据库。严格比较落库前后的时间时，应使用数据库可无损保存的精度，例如：

```java
localDateTime.withNano(0)
```

或者根据实际数据库字段精度统一到毫秒/微秒，但不建议全局放宽所有时间断言。

### 移动类或枚举包路径时

移动生产类后应全局搜索旧包名，包括测试代码：

```bash
rg "旧的完整包名" src
```

仅保证生产代码可以编译还不够，`package` 和 `install` 会继续编译测试代码。

---

## 12. 本次结论

本次没有通过永久关闭测试解决构建问题，而是修复了以下根因：

1. System 模块 H2 测试表缺少两个新字段。
2. 用户服务测试缺少新增的 `EmployeeApi` Bean。
3. Pay 模块测试时间精度高于 H2 的存储精度。
4. IoT 模块三个测试仍引用旧枚举包名。

修复后，已完成定向测试、System 全量测试、Pay 测试、IoT 测试以及完整 Reactor 的分段安装验证，最终日志为：

```text
BUILD SUCCESS
```

后续可以直接使用：

```bash
mvn clean install -Pboot
```

无需添加任何跳过测试参数。

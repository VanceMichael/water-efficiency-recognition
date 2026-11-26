# 合成资料字典

`fixtures/records.json` 是记录数组。`id` 全局唯一，`kind` 是类型，`links` 指向本资料集内的记录。身份按稳定ID判断，不能以名称替代。日期采用ISO 8601；带时区的时间按实际时刻比较。输入可继续新增，样例数量不是产品容量。

## 业务含义

- `equivalence`：同family、restrictor、waterway且standard方法覆盖的型号可共用证据，appearance差异不影响；改restrictor或waterway需重新认定。
- `report`：实验室签发只表明试验资料，证书由市场接收方逐型号发出。
- `withdrawal`：通知可限定型号；证书历史适用区间保留，现行产品使用可被暂停。
- `market`：additionalDocs是申请的必要材料，补正不能修改其他市场已送版本。

## 记录与字段

- `maker`：示例ID为 `maker-a`；业务字段 `name`。
- `lab`：示例ID为 `lab-a`；业务字段 `recognisedMethods`。
- `market`：示例ID为 `market-a`；业务字段 `standards`, `requiredMethods`, `additionalDocs`。
- `model`：示例ID为 `model-a`；业务字段 `family`, `restrictor`, `waterway`, `appearance`, `startsAt`。
- `incoming-model-change`：示例ID为 `model-a2`；业务字段 `restrictor`, `waterway`, `startsAt`, `revision`。
- `sample`：示例ID为 `sample-a`；业务字段 `serial`。
- `report`：示例ID为 `report-a`；业务字段 `standard`, `methods`, `issuedAt`, `digest`。
- `report-use-grant`：示例ID为 `grant-a`；业务字段 `startsAt`, `until`。
- `application-proposal`：示例ID为 `application-a`；业务字段 `productionFrom`。
- `incoming-report-withdrawal`：示例ID为 `withdraw-a`；业务字段 `affectedModels`, `reason`, `at`。

`incoming-`类型及申请、提议记录只是可提交的输入事实，不表示已受理、已签认或已执行。对事实的审核、权限控制和业务后果没有在联调程序里实现。

bay-v1及bay-v2是演练标准编号，等同性规则是本地合成约定，不声称抄录正式湾区标准。

`fixtures/actors.json` 的token只供本地演练。应用应从已验证身份取得权限，不能信任请求自行声明的角色。

身份中的 subjectId 表示该账号代表的业务主体：个人角色代表本人，企业或机构角色代表相应机构；志愿者及行李操作员代表其获授权站点。organisation 是所属机构，不代替个人、学校、采购组或站点的访问范围。账号的实际动作权限仍按其角色及业务关系判断。所有身份均为本地合成账号。

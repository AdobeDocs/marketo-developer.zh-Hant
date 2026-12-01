---
title: 欄位型別
feature: REST API
description: 包含定義、範例和格式的Marketo欄位型別完整清單，包括ISO 8601日期時間、文字區域限制、貨幣和布林值。
exl-id: a0ba9e02-ed42-4be3-9cdd-a97fee9a726e
TQID: 'https://experienceleague.adobe.com/Q-L1NCCS1caYip-niSrBAkp6k37ErzmsLCFvn7fRJW0'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
subfeature_v2:
  - id: ad89fb33-8541-4339-afe7-bb13d1633714
    internal-label: Flow Step
  - id: cf1396d8-ab85-4e93-b35d-d9b573024abf
    internal-label: REST APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: bff6d0849a64e77586d23687e70b085d829d2557
workflow-type: tm+mt
source-wordcount: '463'
ht-degree: 6%
---
# 欄位型別

下表說明Marketo中可用的欄位型別。 如需詳細資訊，請參閱[自訂欄位型別字彙表](https://experienceleague.adobe.com/zh-hant/docs/marketo/using/product-docs/administration/field-management/custom-field-type-glossary)和依欄位型別[&#128279;](https://nation.marketo.com/t5/knowledgebase/marketo-field-limits-by-field-type/ta-p/251613)的Marketo欄位限制。

| 欄位型別 | 說明 | 範例 |
| --- | --- | --- |
| 日期時間 | 用於輸入日期和時間。 遵循[W3C格式](https://www.w3.org/TR/NOTE-datetime) (ISO 8601)。 最佳作法是包含時區位移。 完成日期加上小時和分鐘： `YYYY-MM-DDThh:mm:ssTZD`，其中TZD為`+hh:mm`或`-hh:mm`注意：某些資產API會針對`updatedAt`和`createdAt`傳回「Z+0000」作為TZD。 | 2010-05-07T15:41:32-05:00 |
| 電子郵件 | 接受電子郵件地址的字串欄位 | `<example@example.com>` |
| 浮點數 | 包含實數且可以使用小數位的數字欄位。 | 10.4 |
| 整數 | 整數 | 10 |
| 公式 | 透過操控潛在客戶記錄上呈現之其他欄位的資料而產生值的欄位。 它們不會匯出，且無法用於Smart Campaigns。 | 檢視此[文章](https://experienceleague.adobe.com/zh-hant/docs/marketo/using/product-docs/administration/field-management/create-and-use-a-concatenated-string-formula-field) |
| 百分比 | 以整數表示的百分比 | 30 |
| URL | 限制輸入至URL （包括URL的通訊協定）的文字欄位。 | `<http://example.com/>` |
| 電話 | 電話號碼 | 111-111-1111 |
| 文字區域 | 較長的文字。 | 最多可支援30,000個位元組。 標準ASCII字元每個字元使用1個位元組（最多允許30,000個字元）。 Unicode字元每個字元最多可使用4個位元組（將允許的字元數減少到30,000個字元以下）。 |
| 字串 | 較短的文字 | 文字最多255個字元 |
| 分數 | 可使用「變更分數」流程步驟操作的整數欄位 | 10 |
| 布林值（舊稱Checkbox） | 允許使用者選取True （核取）或False （未核取）值。 | True |
| 貨幣 | 浮點欄位，代表為Marketo訂閱選取的預設貨幣型別 | 10.40 |
| 日期 | 用於日期。 遵循W3C格式。 | 2010-05-07 |
| 參考 | 字串欄位，其中包含其他記錄的索引鍵（外部索引鍵）。 | 聯絡人公司 |

Date和DateTime值必須在`1000-01-01`到`9999-12-31`之間。
轉換成America/Chicago後，內含DateTime的範圍是`1000-01-01T00:00:00`到`9999-12-31T23:59:59`。 日期值不會轉換為時區。

直接物件服務寫入時，會略過此範圍以外的ISO型`Date`和`DateTime`值。
更新會保留現有值，並使用預設值建立。
其他格式錯誤的值會保留其現有處理方式。 傳送明確`null`只會將該屬性設定為SQL `NULL`，不會刪除記錄。
對於MktSync寫入，超出範圍的`Date`和`DateTime`值會以明確的`null`傳送。

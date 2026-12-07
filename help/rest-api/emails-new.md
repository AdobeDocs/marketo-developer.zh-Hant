---
title: 電子郵件
feature: REST API
description: 使用Marketo Asset REST API來擷取電子郵件、管理其內容和核准狀態，以及檢查相依性。
exl-id: b41a3ae5-2b25-4103-84b4-320fc2c44bd6
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
subfeature_v2:
  - id: cf1396d8-ab85-4e93-b35d-d9b573024abf
    internal-label: REST APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 653aace6d3cef4cb20c1e395a52bc85a03d2ee12
workflow-type: tm+mt
source-wordcount: '1631'
ht-degree: 10%
---
# 電子郵件

電子郵件是定義訊息中繼資料和內容設定的資產記錄。 它們也會定義設定和核准狀態。

如需完整API結構描述，請參閱[電子郵件端點參考](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New))。

使用新電子郵件設計工具建立的電子郵件可能會出現在v1電子郵件端點回應中，例如[取得電子郵件](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailUsingGET) (`GET /rest/asset/v1/emails.json`)。 某些欄位可能為Null或不完整。 如需完整的資產詳細資訊，請使用本文中的端點。 若要列出電子郵件，請使用[篩選端點](#filter) (`GET /rest/asset/v2/email/filter`)。

電子郵件是以其Marketo電子郵件識別碼（例如，`146`）識別。 在路徑和下列欄位中使用此ID：

* `contentId`
* `assetId`
* `assetIds`

## 請求標頭 {#access}

若要驗證請求，請在`Authorization`標頭中傳送存取權杖。 如需詳細資訊，請參閱[驗證](authentication.md)。 要求也需要`x-app-type`標頭，設定為`marketo`：

```text
Authorization: Bearer <access_token>
x-app-type: marketo
```

## 權限

對於僅限API的使用者，系統會檢查每個工作區的許可權。 API角色必須在包含資產的工作區中授與許可權。

| 端點 | 必要許可權 |
| --- | --- |
| [依ID取得電子郵件](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_email) | 電子郵件工作區中的唯讀Assets或讀寫Assets |
| [大量取得電子郵件](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_email) | 每封電子郵件工作區中的唯讀Assets或讀寫Assets |
| [列出電子郵件](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_email) | 在要求的工作區（或`folderId`的工作區）中唯讀Assets或讀寫Assets |
| [建立電子郵件](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_email) | 在目的地工作區中讀寫Assets |
| [更新電子郵件](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_email) | 在電子郵件工作區中讀寫Assets |
| [複製電子郵件](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_email) | 在來源電子郵件的工作區和目的地工作區中讀寫Assets |
| [更新電子郵件狀態](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_email) | 在電子郵件工作區中讀寫Assets |
| [刪除電子郵件](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_email) | 在電子郵件工作區中讀寫Assets |
| [大量刪除電子郵件](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_email) | 在每一封電子郵件的工作區中讀寫Assets |
| [取得](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_email)使用的電子郵件 | 唯讀Assets或讀寫Assets |
| [大量取得](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_email)使用的電子郵件 | 唯讀Assets或讀寫Assets |

當請求提供`workspaceId`以及`folderId`或`programId`時，`workspaceId`必須符合該資料夾或程式的工作區。

## 回應

成功的回應包含`success`、`requestId`，且大多數端點包含`result`。 大多數端點會傳回`result`作為[電子郵件物件](#email-object)的陣列。 篩選端點傳回[頁面物件](#filter)，而刪除端點傳回`result`。

### 電子郵件物件

電子郵件物件包含下列欄位：

| 欄位 | 類型 | 說明 |
| --- | --- | --- |
| `id` | 字串 | 電子郵件的Marketo ID。 |
| `name` | 字串 | 電子郵件名稱。 |
| `description` | 字串 | 電子郵件說明。 |
| `appType` | 字串 | 資產的應用程式型別。 |
| `headers` | 物件 | 郵件標頭。 請參閱[標頭](#headers)。 |
| `metadata` | 物件 | 資產的稽核資訊。 請參閱[中繼資料](#metadata)。 |
| `settings` | 物件 | 電子郵件設定。 請參閱[設定](#settings)。 |
| `status` | 字串 | 電子郵件的狀態。 |
| `state` | 字串 | 此版本電子郵件的狀態。 |
| `virtualId` | 字串 | 所有版本的電子郵件共用的識別碼。 |
| `associatedStates` | 陣列 | 資產的版本/狀態（例如，草稿或已核准）。 每個專案都包含`contentId`、`externalId`和`state`。 |
| `appData` | 物件 | 電子郵件的位置和方案內容。 檢視[應用程式資料](#app-data)。 |
| `templateId` | 字串 | 電子郵件所依據之電子郵件範本的ID。 |
| `externalId` | 字串 | 電子郵件的外部識別碼。 |
| `editorContext` | 物件 | 編輯器內容。 包含`dynamicContent` （物件）。 |
| `scriptEngine` | 字串 | 用於電子郵件的指令碼引擎。 |
| `data` | 物件 | 電子郵件內容。 包含`html.body` （字串）、`text.body` （字串）和`text.syncFromHtml` （布林值）。 傳回者：<ul><li>依ID取得</li><li>大量取得</li><li>建立</li><li>更新</li><li>原地複製</li><li>更新電子郵件狀態</li></ul>篩選器未傳回。 |

#### 標頭

郵件標頭包含下列欄位：

| 欄位 | 類型 | 說明 |
| --- | --- | --- |
| `subject` | 字串 | 電子郵件主旨。 建立時需要。 |
| `fromName` | 字串 | 寄件者名稱。 |
| `fromEmail` | 字串 | 寄件者電子郵件地址。 |
| `replyEmail` | 字串 | 回覆電子郵件地址。 |
| `preheader` | 字串 | 標頭文字。 |
| `ccEmails` | 字串陣列 | 副本收件者。 |

#### 中繼資料

中繼資料包含下列稽核欄位：

| 欄位 | 類型 |
| --- | --- |
| `createdBy` | 字串 |
| `createdAt` | 字串 |
| `createdById` | 字串 |
| `createdByAepId` | 字串 |
| `modifiedBy` | 字串 |
| `modifiedAt` | 字串 |
| `modifiedById` | 字串 |
| `modifiedByAepId` | 字串 |

#### 設定

下表顯示要求中接受哪些設定並在回應中傳回哪些設定：

| 欄位 | 類型 | 請求 | 回應 |
| --- | --- | --- | --- |
| `isOperational` | 布林值 | 是 | 是 |
| `isTextOnly` | 布林值 | 是 | 是 |
| `isWebPageView` | 布林值 | 是 | 是 |
| `enableUrlTracking` | 布林值 | 是 | 是 |
| `brandedDomain` | 字串 | 是 | 是 |
| `dedicatedIp` | 字串 | 是 | 無 |
| `disableOpenTracking` | 布林值 | 無 | 是 |

#### 應用程式資料

應用程式資料會說明電子郵件的位置和程式內容：

| 欄位 | 類型 | 請求 | 回應 | 說明 |
| --- | --- | --- | --- | --- |
| `editorType` | 字串 | 是 | 是 | 編輯器型別。 |
| `workspaceId` | 字串 | 是 | 是 | Workspace ID。 |
| `folderId` | 字串 | 是 | 是 | 資料夾ID。 |
| `programId` | 字串 | 是 | 是 | 方案ID。 在回應中，僅當電子郵件位於方案下時才會出現。 |
| `programName` | 字串 | 無 | 是 | 計畫名稱。 只有當電子郵件存在於方案下時才會出現。 |
| `programType` | 字串 | 無 | 是 | 計畫型別。 只有當電子郵件存在於方案下時才會出現。 |

### 錯誤次數

錯誤回應包含`success`、`requestId`和`errors`陣列。 每個專案可包含以下欄位：

| 欄位 | 類型 | 說明 |
| --- | --- | --- |
| `key` | 字串 | 錯誤金鑰。 |
| `message` | 字串 | 錯誤訊息。 |
| `code` | 字串 | 錯誤碼。 |
| `dynamicMessage` | 字串 | 含有動態值的錯誤訊息。 |
| `type` | 字串 | 專案的嚴重程度： `info`、`warning`或`error`。 |
| `source` | 字串 | 專案的來源。 例如：<ul><li>`validation`</li><li>`template`</li><li>`fragment`</li><li>`message_render`</li><li>`asset_publish`</li></ul> |
| `errorMessage` | 字串 | 錯誤訊息。 |
| `errorPosition` | 物件 | 專案參照的內容位置（適用於指令碼/驗證錯誤）。 |

## 查詢

依Marketo電子郵件ID、ID清單或篩選端點擷取電子郵件中繼資料。

### 依ID

傳回單一電子郵件，包括其內容。

#### 請求

```http
GET /rest/asset/v2/email/{id}
x-app-type: marketo
```

#### 回應

```json
{
  "success": true,
  "requestId": "7b3c#1900ab12cd3",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "appType": "marketo",
      "headers": {
        "subject": "Test email",
        "fromEmail": "sender@example.com",
        "fromName": "Example Sender",
        "replyEmail": "sender@example.com"
      },
      "metadata": {
        "createdBy": "Example User",
        "createdAt": "2026-06-25T11:39:46Z+0000",
        "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
        "modifiedBy": "Example User",
        "modifiedAt": "2026-08-07T09:42:08Z+0000",
        "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
      },
      "settings": {
        "isOperational": false,
        "isWebPageView": false,
        "isTextOnly": false,
        "disableOpenTracking": false,
        "enableUrlTracking": false,
        "brandedDomain": "www.example.com"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "6a3d138255aab02cd7ace5fb",
      "associatedStates": [
        {
          "contentId": "146",
          "externalId": "146",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "templateId": "BodeaNewsletter",
      "externalId": "146",
      "editorContext": {
        "dynamicContent": {}
      },
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><h1>Test email</h1></body></html>"
        },
        "text": {
          "body": "Test email",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### 大量取得

在單一請求中依ID擷取多封電子郵件，包括其內容。 `assetIds`為必要項。 每個請求最多接受20個資產。

#### 請求

```http
POST /rest/asset/v2/email/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### 回應

回應的格式與[By ID](#by-id)相同，`result`中每個資產有一個[電子郵件物件](#email-object)。

### 篩選器

篩選器端點會在工作區中搜尋並支援其他查詢引數。 `workspaceId`為必要項。

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| `workspaceId` | 字串 | 必填。 用來限定篩選要求範圍的Workspace識別碼。 |
| `folderId` | 字串 | 將結果篩選為單一資料夾或程式。 |
| `folderType` | 字串 | `folderId`的型別： `Folder`或`Program`。 |
| `status` | 字串陣列 | 依一或多個電子郵件狀態篩選的重複引數。 |
| `pageIndex` | 整數 | 分頁結果的頁面索引從零開始。 |
| `pageSize` | 整數 | 每頁要傳回的結果數上限。 最大值為50。 |
| `createdAtStart` | 字串 | 傳回在此時間戳記之上或之後建立的資產。 |
| `createdAtEnd` | 字串 | 傳回在此時間戳記之上或之前建立的資產。 |
| `modifiedAtStart` | 字串 | 傳回在此時間戳記當天或之後修改的資產。 |
| `modifiedAtEnd` | 字串 | 傳回在此時間戳記當天或之前修改的資產。 |
| `name` | 字串 | 依電子郵件名稱篩選結果。 |
| `sortKey` | 字串 | 選取用來排序結果的欄位。 |
| `sortOrder` | 字串 | 設定排序方向： `ASC`或`DESC`。 |
| `isCreatedByMe` | 布林值 | 將結果限製為目前使用者建立的資產。 |
| `isModifiedByMe` | 布林值 | 將結果限製為目前使用者上次修改的資產。 |
| `templateId` | 字串 | 依範本識別碼篩選結果。 |
| `scriptEngine` | 字串 | 依指令碼引擎設定篩選結果。 |
| `isValueNonNullable` | 字串 | 根據值是否為不可為空的進行篩選。 |
| `includeArchived` | 布林值 | 在結果中包含已封存的資產。 |

若要依名稱尋找電子郵件，請使用`name`引數。

#### 請求

```http
GET /rest/asset/v2/email/filter?workspaceId=1&folderId=11715&folderType=Folder&status=draft&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### 回應

`result`是一個頁面物件，包含`totalItems`、`pageSize`、`currentPage`和[電子郵件物件](#email-object)的`items`陣列。 專案不包含`data`。

`totalItems`計數包含A/B測試變體。 但是，`items`中未傳回A/B測試變體電子郵件本身。

```json
{
  "success": true,
  "requestId": "5dd1#1900ab13011",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "146",
        "name": "Test email",
        "appType": "marketo",
        "headers": {
          "subject": "Test email",
          "fromEmail": "sender@example.com",
          "fromName": "Example Sender",
          "replyEmail": "sender@example.com"
        },
        "metadata": {
          "createdBy": "Example User",
          "createdAt": "2026-06-25T11:39:46Z+0000",
          "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
          "modifiedBy": "Example User",
          "modifiedAt": "2026-08-07T09:42:08Z+0000",
          "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
        },
        "settings": {
          "isOperational": false,
          "isWebPageView": false,
          "isTextOnly": false,
          "disableOpenTracking": false,
          "enableUrlTracking": false,
          "brandedDomain": "www.example.com"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "6a3d138255aab02cd7ace5fb",
        "associatedStates": [
          {
            "contentId": "146",
            "externalId": "146",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "11715"
        },
        "templateId": "BodeaNewsletter",
        "externalId": "146",
        "editorContext": {
          "dynamicContent": {}
        },
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## 建立

若要建立電子郵件，請傳送JSON裝載。 需要`name`、`appData`和`headers`。 `headers.subject`為必要項，且`appData`必須至少包含`folderId`、`workspaceId`或`programId`其中之一。

### 建立欄位

請求接受以下欄位：

| 欄位 | 類型 | 說明 |
| --- | --- | --- |
| `name` | 字串 | 必填。 電子郵件名稱。 |
| `description` | 字串 | 電子郵件說明。 |
| `appData` | 物件 | 必填。 電子郵件的建立位置及編輯方式。 檢視要求欄位的[應用程式資料](#app-data)。 |
| `headers` | 物件 | 必填。 郵件標頭。 `subject`為必要項。 如需欄位，請參閱[標頭](#headers)。 |
| `settings` | 物件 | 電子郵件設定。 如需要求欄位，請參閱[設定](#settings)。 |
| `data` | 物件 | 電子郵件內容： `html.body`、`text.body`、`text.syncFromHtml`。 |
| `editorContext` | 物件 | 編輯器內容： `dynamicContent`。 |
| `templateId` | 字串 | 建立電子郵件的來源電子郵件範本ID。 提供時，範本的內容會覆寫請求中傳送的任何`data`。 |

### 請求

```http
POST /rest/asset/v2/email
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test email",
  "appData": {
    "workspaceId": "1",
    "folderId": "11715"
  },
  "headers": {
    "subject": "Test email",
    "fromName": "Example Sender",
    "fromEmail": "sender@example.com",
    "replyEmail": "sender@example.com"
  },
  "settings": {
    "isOperational": false,
    "isTextOnly": false,
    "isWebPageView": false,
    "enableUrlTracking": false
  },
  "templateId": "BodeaNewsletter"
}
```

### 回應

傳回建立的電子郵件作為[電子郵件物件](#email-object)，格式與[By ID](#by-id)相同。

## 更新

若要更新電子郵件，請指定其Marketo電子郵件ID，並傳送您要變更的欄位。 所有屬性都是選用的，不需要標題欄位。 要求接受下列欄位，如[建立](#create)中所述：

* `name`
* `description`
* `headers`
* `settings`
* `data`
* `editorContext`
* `templateId`

提供`templateId`時，範本的內容會覆寫電子郵件的現有內容以及請求中傳送的任何`data`。

### 請求

```http
POST /rest/asset/v2/email/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "description": "Updated test email",
  "headers": {
    "subject": "Test email - updated",
    "preheader": "Read the latest release notes"
  },
  "settings": {
    "enableUrlTracking": true
  }
}
```

### 回應

以與[By ID](#by-id)相同的格式，將更新的電子郵件傳回為[電子郵件物件](#email-object)。

## 管理狀態

電子郵件使用草稿和核准的生命週期。 若要變更電子郵件的核准狀態，請使用狀態轉換端點。 需要`contentId`和`action`。

有效的`action`值為：

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### 請求

```http
POST /rest/asset/v2/email/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "146",
  "action": "approve"
}
```

### 回應

轉換後的電子郵件會以[電子郵件物件](#email-object)傳回，格式與[By ID](#by-id)相同。

## 原地複製

若要建立現有電子郵件的復本，請使用複製端點。 需要`assetId`、`newAsset.name`和`newAsset.appData`。 `newAsset.description`是選用專案。

`newAsset.appData`會識別目的地資料夾、程式或工作區。 它必須包含至少一個`folderId`、`workspaceId`或`programId`。 當`workspaceId`與`folderId`或`programId`一起提供時，它必須與該資料夾或程式的工作區相符。

### 請求

```http
POST /rest/asset/v2/email/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
  "newAsset": {
    "name": "Test email - copy",
    "description": "Cloned from Test email",
    "appData": {
      "workspaceId": "1",
      "folderId": "11715"
    }
  }
}
```

### 回應

以[電子郵件物件](#email-object)傳回新電子郵件，格式與[By ID](#by-id)相同。

## 刪除

若要刪除電子郵件，請指定其Marketo電子郵件ID。

### 請求

```http
POST /rest/asset/v2/email/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

此端點取得路徑中的資產`id`，且未定義要求內文。

### 回應

```json
{
  "success": true,
  "requestId": "4c1a#1900ab13a02"
}
```

### 大量刪除

在單一請求中依ID刪除多封電子郵件。 `assetIds`為必要項。 每個請求最多接受20個資產。

若要刪除資產（即使其他資產參考這些資產），請將`ignoreUsedBy`設為`true`。

#### 請求

```http
POST /rest/asset/v2/email/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ],
  "ignoreUsedBy": false
}
```

#### 回應

```json
{
  "success": true,
  "requestId": "8e2d#1900ab13b44"
}
```

## 使用者

若要擷取參考電子郵件的資產，請使用`usedby`端點。 `assetId`為必要項。 `pageIndex`、`pageSize`和`type`是選用專案。

### 請求

```http
POST /rest/asset/v2/email/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
  "pageIndex": 0,
  "pageSize": 20,
  "type": "all"
}
```

### 回應

`result`是參考資產的陣列。 每個專案都包含以下欄位：

* `id`
* `name`
* `appData`，包含`editorType`、`folderId`和`workspaceId`
* `channel`
* `contentType`
* `externalId`

`pageDetails`包含`totalItems`、`pageSize`和`currentPage`。

下列回應適用於沒有其他資產參考的電子郵件：

```json
{
  "success": true,
  "requestId": "a71f#1900ab13c55",
  "result": [],
  "pageDetails": {
    "totalItems": 0,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### 大量使用者

傳回是否使用每個指定的電子郵件，以及使用的位置數目(`count`)。 它不會傳回參照資產本身。 `assetIds`為必要項。 每個請求最多接受50個資產。

#### 請求

```http
POST /rest/asset/v2/email/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### 回應

```json
{
  "success": true,
  "requestId": "c93b#1900ab13d66",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "count": 0,
      "used": false
    },
    {
      "id": "147",
      "name": "Test email 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## 附註

* 大量取得和大量刪除每個請求最多接受20個資產。 使用的批次最多接受50個。
* 篩選器端點的`pageSize`的最大值為50。
* 針對可用欄位的完整結構描述，使用[端點參考](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New))。

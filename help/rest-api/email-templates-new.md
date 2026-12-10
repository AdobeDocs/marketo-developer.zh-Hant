---
title: 電子郵件範本
feature: REST API
description: 使用Marketo Asset REST API來擷取電子郵件範本、管理其內容和核准狀態，以及檢查相依性。
exl-id: 50bb0047-d6ea-4c94-a900-18c37b17a147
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
source-git-commit: 741b289cb5f7ee7fb3d3fe73730b56b86cd0d955
workflow-type: tm+mt
source-wordcount: '1435'
ht-degree: 7%
---
# 電子郵件範本

電子郵件範本定義建立電子郵件時使用的結構和可重複使用的版面。

如需完整API結構描述，請參閱[電子郵件範本端點參考](https://developer.adobe.com/marketo-apis/api/asset#tag/Email-Templates-(New))。

使用新電子郵件設計工具建立的電子郵件範本會顯示在v1電子郵件範本端點回應中，例如[取得電子郵件範本](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailTemplatesUsingGET) (`GET /rest/asset/v1/emailTemplates.json`)。 某些欄位為空白或不完整。 如需完整的資產詳細資訊，請使用本文中的端點。 若要列出電子郵件範本，請使用[篩選端點](#filter) (`GET /rest/asset/v2/emailtemplate/filter`)。

其資產`id` （例如`699d693f27db741b95231274`）可識別電子郵件範本。 在路徑和下列欄位中使用此ID：

* `contentId`
* `assetId`
* `assetIds`

範本的Marketo ID在`externalId`中傳回。

## 請求標頭

若要驗證請求，請在`Authorization`標頭中傳送存取權杖。 如需詳細資訊，請參閱[驗證](authentication.md)。 要求也需要`x-app-type`標頭，設定為`marketo`：

電子郵件範本由其資產`id` （例如`699d693f27db741b95231274`）識別。 在路徑和下列欄位中使用此ID：

* `contentId`
* `assetId`
* `assetIds`

範本的Marketo ID在`externalId`中傳回。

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
| [依Id](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_emailtemplate)取得電子郵件範本 | 範本工作區中的唯讀Assets或讀寫Assets |
| [大量取得電子郵件範本](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_emailtemplate) | 每個範本的工作區中的唯讀Assets或讀寫Assets |
| [列出電子郵件範本](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_emailtemplate) | 在要求的工作區（或`folderId`的工作區）中唯讀Assets或讀寫Assets |
| [建立電子郵件範本](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_emailtemplate) | 在目的地工作區中讀寫Assets |
| [更新電子郵件範本](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_emailtemplate) | 在範本的工作區中讀寫Assets |
| [複製電子郵件範本](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_emailtemplate) | 在來源範本的工作區和目的地工作區中讀寫Assets |
| [更新電子郵件範本狀態](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_emailtemplate) | 在範本的工作區中讀寫Assets |
| [刪除電子郵件範本](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_emailtemplate) | 在範本的工作區中讀寫Assets |
| [大量刪除電子郵件範本](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_emailtemplate) | 在每一個範本的工作區中讀寫Assets |
| [取得](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_emailtemplate)使用的電子郵件範本 | 唯讀Assets或讀寫Assets |
| [大量取得](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_emailtemplate)使用的電子郵件範本 | 唯讀Assets或讀寫Assets |

當請求提供`workspaceId`以及`folderId`時，`workspaceId`必須符合該資料夾的工作區。

## 回應

成功的回應包含`success`、`requestId`，且大多數端點包含`result`。 大多數端點會傳回`result`作為[電子郵件範本物件](#email-template-object)的陣列。 篩選端點傳回[頁面物件](#filter)，而刪除端點傳回`result`。

### 電子郵件範本物件

電子郵件範本物件包含下列欄位：

| 欄位 | 類型 | 說明 |
| --- | --- | --- |
| `id` | 字串 | 電子郵件範本的資產ID。 |
| `name` | 字串 | 電子郵件範本名稱。 |
| `description` | 字串 | 電子郵件範本說明。 |
| `appType` | 字串 | 資產的應用程式型別。 |
| `metadata` | 物件 | 資產的稽核資訊。 請參閱[中繼資料](#metadata)。 |
| `status` | 字串 | 電子郵件範本的狀態。 |
| `state` | 字串 | 此版本電子郵件範本的狀態。 |
| `virtualId` | 字串 | 所有版本的電子郵件範本共用的識別碼。 |
| `associatedStates` | 陣列 | 資產的版本/狀態（例如，草稿或已核准）。 每個專案都包含`contentId`、`externalId`和`state`。 |
| `version` | 整數 | 電子郵件範本的版本號碼。 |
| `appData` | 物件 | 電子郵件範本的位置。 包含`editorType`、`folderId`和`workspaceId`。 |
| `externalId` | 字串 | 電子郵件範本的Marketo ID。 |
| `scriptEngine` | 字串 | 用於電子郵件範本的指令碼引擎。 |
| `data` | 物件 | 電子郵件範本內容。 包含`html.body` （字串）、`text.body` （字串）和`text.syncFromHtml` （布林值）。 傳回者：<ul><li>依ID取得</li><li>大量取得</li><li>建立</li><li>更新</li><li>原地複製</li><li>更新電子郵件範本狀態</li></ul>篩選器未傳回。 |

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

您可以依資產ID、ID清單或篩選端點來擷取電子郵件範本中繼資料。

### 依ID

傳回單一電子郵件範本，包括其內容。

#### 請求

```http
GET /rest/asset/v2/emailtemplate/{id}
x-app-type: marketo
```

#### 回應

```json
{
  "success": true,
  "requestId": "14f9e#1900ab14001",
  "result": [
    {
      "id": "699d693f27db741b95231274",
      "name": "Cloned Email Template - 1",
      "description": "Clone of original",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:02:55Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:02:55Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d693f27db741b95231273",
      "associatedStates": [
        {
          "contentId": "699d693f27db741b95231274",
          "externalId": "1038",
          "state": "draft"
        }
      ],
      "version": 0,
      "appData": {
        "workspaceId": "1",
        "folderId": "1360"
      },
      "externalId": "1038",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><table><tr><td>Template content</td></tr></table></body></html>"
        },
        "text": {
          "body": "Template content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### 大量取得

在單一請求中依ID擷取多個電子郵件範本，包括其內容。 `assetIds`為必要項。 每個請求最多接受20個資產。

#### 請求

```http
POST /rest/asset/v2/emailtemplate/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ]
}
```

#### 回應

回應的格式與[By ID](#by-id)相同，`result`中每個資產有一個[電子郵件範本物件](#email-template-object)。

### 篩選器

篩選器端點會在工作區中搜尋。 `workspaceId`引數為必要項。

| 參數 | 類型 | 說明 |
| --- | --- | --- |
| `workspaceId` | 字串 | 必填。 用來限定篩選要求範圍的Workspace識別碼。 |
| `folderId` | 字串 | 將結果篩選為單一資料夾或程式。 |
| `folderType` | 字串 | `folderId`的型別： `Folder`或`Program`。 |
| `status` | 字串陣列 | 依一或多個狀態篩選的重複引數。 |
| `pageIndex` | 整數 | 分頁結果的頁面索引從零開始。 |
| `pageSize` | 整數 | 每頁要傳回的結果數上限。 最大值為50。 |
| `createdAtStart` | 字串 | 傳回在此時間戳記之上或之後建立的資產。 |
| `createdAtEnd` | 字串 | 傳回在此時間戳記之上或之前建立的資產。 |
| `modifiedAtStart` | 字串 | 傳回在此時間戳記當天或之後修改的資產。 |
| `modifiedAtEnd` | 字串 | 傳回在此時間戳記當天或之前修改的資產。 |
| `name` | 字串 | 依電子郵件範本名稱篩選結果。 |
| `sortKey` | 字串 | 選取用來排序結果的欄位。 |
| `sortOrder` | 字串 | 設定排序方向： `ASC`或`DESC`。 |
| `isCreatedByMe` | 布林值 | 將結果限製為目前使用者建立的資產。 |
| `isModifiedByMe` | 布林值 | 將結果限製為目前使用者上次修改的資產。 |
| `scriptEngine` | 字串 | 依指令碼引擎設定篩選結果。 |
| `isValueNonNullable` | 字串 | 根據值是否為不可為空的進行篩選。 |
| `includeArchived` | 布林值 | 在結果中包含已封存的資產。 |

若要依名稱尋找範本，請使用`name`引數。

#### 請求

```http
GET /rest/asset/v2/emailtemplate/filter?workspaceId=1&folderId=1360&folderType=Folder&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### 回應

`result`是一個頁面物件，包含`totalItems`、`pageSize`、`currentPage`和[電子郵件範本物件](#email-template-object)的`items`陣列。 專案不包含`data`。

```json
{
  "success": true,
  "requestId": "33c4#1900ab1402f",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d693f27db741b95231274",
        "name": "Cloned Email Template - 1",
        "description": "Clone of original",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:02:55Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:02:55Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d693f27db741b95231273",
        "associatedStates": [
          {
            "contentId": "699d693f27db741b95231274",
            "externalId": "1038",
            "state": "draft"
          }
        ],
        "version": 0,
        "appData": {
          "workspaceId": "1",
          "folderId": "1360"
        },
        "externalId": "1038",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## 建立

若要建立電子郵件範本，請傳送JSON裝載。 需要`name`和`appData`。 `appData`必須至少包含一個`folderId`或`workspaceId`。

### 建立欄位

請求接受以下欄位：

| 欄位 | 類型 | 說明 |
| --- | --- | --- |
| `name` | 字串 | 必填。 電子郵件範本名稱。 |
| `description` | 字串 | 電子郵件範本說明。 |
| `appData` | 物件 | 必填。 範本的儲存位置及編輯方式： `editorType`、`folderId`、`workspaceId`。 |
| `data` | 物件 | 電子郵件範本內容： `html.body`、`text.body`、`text.syncFromHtml`。 |
| `editorContext` | 物件 | 編輯器內容： `dynamicContent`。 |

### 請求

```http
POST /rest/asset/v2/emailtemplate
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Newsletter Template",
  "description": "Core responsive template",
  "appData": {
    "workspaceId": "1",
    "folderId": "1360"
  },
  "data": {
    "html": {
      "body": "<html><body><table><tr><td>Template content</td></tr></table></body></html>"
    },
    "text": {
      "syncFromHtml": true
    }
  }
}
```

### 回應

傳回建立的電子郵件範本為[電子郵件範本物件](#email-template-object)，格式與[By ID](#by-id)相同。

## 更新

若要更新範本，請指定其資產ID並傳送您要變更的欄位。 所有屬性都是選用的。 要求接受下列欄位，如[建立](#create)中所述：

* `name`
* `description`
* `data`
* `editorContext`

### 請求

```http
POST /rest/asset/v2/emailtemplate/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Newsletter Template v2",
  "description": "Updated responsive template"
}
```

### 回應

以與[By ID](#by-id)相同的格式，將更新的電子郵件範本傳回為[電子郵件範本物件](#email-template-object)。

## 管理狀態

電子郵件範本使用草稿和已核准的生命週期。 若要變更範本的核准狀態，請使用狀態轉換端點。 需要`contentId`和`action`。

有效的`action`值為：

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### 請求

```http
POST /rest/asset/v2/emailtemplate/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d693f27db741b95231274",
  "action": "approve"
}
```

### 回應

轉換後傳回電子郵件範本，作為[電子郵件範本物件](#email-template-object)，格式與[By ID](#by-id)相同。

## 原地複製

若要建立現有範本的復本，請使用複製端點。 需要`assetId`、`newAsset.name`和`newAsset.appData`。 `newAsset.description`是選用專案。

`newAsset.appData`會識別目的地資料夾或工作區。 它必須包含至少一個`folderId`或`workspaceId`。 當兩者都提供時，`workspaceId`必須符合資料夾的工作區。

### 請求

```http
POST /rest/asset/v2/emailtemplate/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d693f27db741b95231274",
  "newAsset": {
    "name": "Cloned Email Template - 2",
    "description": "Clone of original",
    "appData": {
      "workspaceId": "1",
      "folderId": "1360"
    }
  }
}
```

### 回應

傳回新的電子郵件範本為[電子郵件範本物件](#email-template-object)，格式與[By ID](#by-id)相同。

## 刪除

若要刪除範本，請指定其資產ID。

### 請求

```http
POST /rest/asset/v2/emailtemplate/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

此端點會採用路徑中的範本ID，且不會定義要求內文。

### 回應

```json
{
  "success": true,
  "requestId": "5b2e#1900ab140d1"
}
```

### 大量刪除

在單一請求中依ID刪除多個電子郵件範本。 `assetIds`為必要項。 每個請求最多接受20個資產。

若要刪除資產（即使其他資產參考這些資產），請將`ignoreUsedBy`設為`true`。

#### 請求

```http
POST /rest/asset/v2/emailtemplate/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ],
  "ignoreUsedBy": false
}
```

#### 回應

```json
{
  "success": true,
  "requestId": "7a3c#1900ab140e2"
}
```

## 使用者

若要擷取參考範本的資產，請使用`usedby`端點。 `assetId`為必要項。 `pageIndex`、`pageSize`和`type`是選用專案。

### 請求

```http
POST /rest/asset/v2/emailtemplate/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d693f27db741b95231274",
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

```json
{
  "success": true,
  "requestId": "9d4f#1900ab140f3",
  "result": [
    {
      "id": "6a3d138255aab02cd7ace5fc",
      "name": "Test email",
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "channel": "email",
      "contentType": "email",
      "externalId": "146"
    }
  ],
  "pageDetails": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### 大量使用者

傳回是否使用每個指定的電子郵件範本及其使用的地標數目(`count`)。 它不會傳回參照資產本身。 `assetIds`為必要項。 每個請求最多接受50個資產。

#### 請求

```http
POST /rest/asset/v2/emailtemplate/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ]
}
```

#### 回應

```json
{
  "success": true,
  "requestId": "b15e#1900ab14104",
  "result": [
    {
      "id": "699d693f27db741b95231274",
      "name": "Cloned Email Template - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d693f27db741b95231280",
      "name": "Cloned Email Template - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## 附註

* 大量取得和大量刪除每個請求最多接受20個資產。 使用的批次最多接受50個。
* 篩選器端點的`pageSize`的最大值為50。
* 針對可用欄位的完整結構描述，使用[端點參考](https://developer.adobe.com/marketo-apis/api/asset#tag/Email-Templates-(New))。

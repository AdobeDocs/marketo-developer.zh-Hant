---
title: 片段
feature: REST API
description: 使用Marketo Asset REST API來擷取片段、管理其內容和核准狀態，以及檢查相依性。
exl-id: 9dd532d1-1dd7-4581-86dd-1943fab66cbb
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
source-wordcount: '1401'
ht-degree: 8%
---
# 片段

片段是可重複使用的內容資產，可供其他資產（例如電子郵件）參考。

如需完整API結構描述，請參閱[片段端點參考](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New))。

使用新電子郵件設計工具建立的片段可能會出現在v1片段端點回應中，例如[取得片段](https://developer.adobe.com/marketo-apis/api/asset#operation/getSnippetUsingGET) (`GET /rest/asset/v1/snippets.json`)。 某些欄位可能為Null或不完整。 如需完整的資產詳細資訊，請使用本文中的端點。 若要列出片段，請使用[篩選端點](#filter) (`GET /rest/asset/v2/fragment/filter`)。

片段由其資產`id` （例如`699d6a06ee4ffd32f6a3604a`）識別。 在路徑和下列欄位中使用此ID：

* `contentId`
* `assetId`
* `assetIds`

在`externalId`中傳回片段的Marketo ID。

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
| [依ID取得片段](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_fragment) | 片段工作區中的唯讀Assets或讀寫Assets |
| [大量取得片段](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_fragment) | 每個片段工作區中的唯讀Assets或讀寫Assets |
| [清單片段](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_fragment) | 在要求的工作區（或`folderId`的工作區）中唯讀Assets或讀寫Assets |
| [建立片段](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_fragment) | 在目的地工作區中讀寫Assets |
| [更新片段](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_fragment) | 在片段的工作區中讀寫Assets |
| [復製片段](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_fragment) | 在來源片段的工作區和目的地工作區中讀寫Assets |
| [更新片段狀態](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_fragment) | 在片段的工作區中讀寫Assets |
| [刪除片段](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_fragment) | 在片段的工作區中讀寫Assets |
| [大量刪除片段](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_fragment) | 在每個片段的工作區中讀寫Assets |
| [取得](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_fragment)使用的片段 | 唯讀Assets或讀寫Assets |
| [大量取得](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_fragment)使用的片段 | 唯讀Assets或讀寫Assets |

當請求提供`workspaceId`以及`folderId`時，`workspaceId`必須符合該資料夾的工作區。

## 回應

成功的回應包含`success`、`requestId`，且大多數端點包含`result`。 大部分端點會傳回`result`作為[片段物件](#fragment-object)的陣列。 篩選端點傳回[頁面物件](#filter)，而刪除端點傳回`result`。

### 片段物件

片段物件包含下列欄位：

| 欄位 | 類型 | 說明 |
| --- | --- | --- |
| `id` | 字串 | 片段的資產ID。 |
| `name` | 字串 | 片段名稱。 |
| `description` | 字串 | 片段說明。 |
| `appType` | 字串 | 資產的應用程式型別。 |
| `metadata` | 物件 | 資產的稽核資訊。 請參閱[中繼資料](#metadata)。 |
| `settings` | 物件 | 片段設定。 包含`fragmentType` （字串）、`fragmentSubType` （字串）和`supportedChannels` （字串陣列）。 |
| `thumbnail` | 物件 | 包含`url`：縮圖影像，通常是base64編碼的資料URI。 |
| `status` | 字串 | 片段的狀態。 |
| `state` | 字串 | 此版本片段的狀態。 |
| `virtualId` | 字串 | 片段所有版本共用的識別碼。 |
| `associatedStates` | 陣列 | 資產的版本/狀態（例如，草稿或已核准）。 每個專案都包含`contentId`、`externalId`和`state`。 |
| `appData` | 物件 | 片段的位置。 包含`editorType`、`folderId`和`workspaceId`。 |
| `externalId` | 字串 | 片段的Marketo ID。 |
| `editorContext` | 物件 | 編輯器內容。 包含`dynamicContent` （物件）。 |
| `scriptEngine` | 字串 | 用於片段的指令碼引擎。 |
| `themeId` | 字串 | 與片段關聯的主題識別碼。 |
| `data` | 物件 | 片段內容。 包含`html.body` （字串）、`text.body` （字串）和`text.syncFromHtml` （布林值）。 傳回者：<ul><li>依ID取得</li><li>大量取得</li><li>建立</li><li>更新</li><li>原地複製</li><li>更新片段狀態</li></ul>篩選器未傳回。 |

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

您可以依資產ID、ID清單或篩選端點來擷取片段中繼資料。

### 依ID

傳回單一片段，包括其內容。

#### 請求

```http
GET /rest/asset/v2/fragment/{id}
x-app-type: marketo
```

#### 回應

```json
{
  "success": true,
  "requestId": "fa0f#1900ab15001",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "description": "Test fragment",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:06:14Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:06:14Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "settings": {
        "fragmentType": "visual",
        "supportedChannels": [
          "email"
        ]
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d6a06ee4ffd32f6a36049",
      "associatedStates": [
        {
          "contentId": "699d6a06ee4ffd32f6a3604a",
          "externalId": "1",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "1364"
      },
      "externalId": "1",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<div><h1>Fragment content</h1></div>"
        },
        "text": {
          "body": "Fragment content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### 大量取得

在單一請求中依ID擷取多個片段，包括其內容。 `assetIds`為必要項。 每個請求最多接受20個資產。

#### 請求

```http
POST /rest/asset/v2/fragment/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### 回應

回應的格式與[By ID](#by-id)相同，`result`中每個資產有一個[片段物件](#fragment-object)。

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
| `name` | 字串 | 依片段名稱篩選結果。 |
| `fragmentType` | 字串 | 依片段型別篩選結果。 |
| `sortKey` | 字串 | 選取用來排序結果的欄位。 |
| `sortOrder` | 字串 | 設定排序方向： `ASC`或`DESC`。 |
| `isCreatedByMe` | 布林值 | 將結果限製為目前使用者建立的資產。 |
| `isModifiedByMe` | 布林值 | 將結果限製為目前使用者上次修改的資產。 |
| `scriptEngine` | 字串 | 依指令碼引擎設定篩選結果。 |
| `isValueNonNullable` | 字串 | 根據值是否為不可為空的進行篩選。 |
| `includeArchived` | 布林值 | 在結果中包含已封存的資產。 |

若要依名稱尋找片段，請使用`name`引數。

#### 請求

```http
GET /rest/asset/v2/fragment/filter?workspaceId=1&fragmentType=visual&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### 回應

`result`是一個頁面物件，包含`totalItems`、`pageSize`、`currentPage`和[片段物件](#fragment-object)的`items`陣列。 專案不包含`data`。

```json
{
  "success": true,
  "requestId": "f9cc#1900ab1504a",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d6a06ee4ffd32f6a3604a",
        "name": "Test Fragment - 1",
        "description": "Test fragment",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:06:14Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:06:14Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "settings": {
          "fragmentType": "visual",
          "supportedChannels": [
            "email"
          ]
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d6a06ee4ffd32f6a36049",
        "associatedStates": [
          {
            "contentId": "699d6a06ee4ffd32f6a3604a",
            "externalId": "1",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "1364"
        },
        "externalId": "1",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## 建立

若要建立片段，請傳送JSON裝載。 需要`name`、`appData`和`settings`。 `appData`必須包含至少一個`folderId`或`workspaceId`，而`settings`必須包含`fragmentType`和`supportedChannels`。

### 建立欄位

請求接受以下欄位：

| 欄位 | 類型 | 說明 |
| --- | --- | --- |
| `name` | 字串 | 必填。 片段名稱。 |
| `description` | 字串 | 片段說明。 |
| `appData` | 物件 | 必填。 片段的儲存位置及編輯方式： `editorType`、`folderId`、`workspaceId`。 |
| `settings` | 物件 | 必填。`fragmentType` （必要）會識別片段類別。 `fragmentSubType`進一步定義片段格式。`supportedChannels` （必要）列出可使用片段的管道。 |
| `data` | 物件 | 片段內容： `html.body`、`text.body`、`text.syncFromHtml`。 |
| `editorContext` | 物件 | 編輯器內容： `dynamicContent`。 |

### 請求

```http
POST /rest/asset/v2/fragment
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1",
  "description": "Test fragment",
  "appData": {
    "workspaceId": "1",
    "folderId": "1364"
  },
  "settings": {
    "fragmentType": "visual",
    "supportedChannels": [
      "email"
    ]
  },
  "data": {
    "html": {
      "body": "<div><h1>Fragment content</h1></div>"
    }
  }
}
```

### 回應

傳回建立的片段為[片段物件](#fragment-object)，格式與[By ID](#by-id)相同。

## 更新

要更新片段，請指定其資產ID並傳送您要變更的欄位。 所有屬性都是選用的，而且不需要`settings`欄位。 要求接受下列欄位，如[建立](#create)中所述：

* `name`
* `description`
* `data`
* `editorContext`
* `settings`

### 請求

```http
POST /rest/asset/v2/fragment/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1 v2",
  "description": "Updated test fragment",
  "data": {
    "html": {
      "body": "<div><h1>Updated fragment content</h1></div>"
    }
  }
}
```

### 回應

以與[By ID](#by-id)相同的格式，將更新的片段傳回為[片段物件](#fragment-object)。

## 管理狀態

片段使用草稿和已核准的生命週期。 若要變更片段的核准狀態，請使用狀態轉換端點。 需要`contentId`和`action`。

有效的`action`值為：

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### 請求

```http
POST /rest/asset/v2/fragment/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d6a06ee4ffd32f6a3604a",
  "action": "approve"
}
```

### 回應

轉換後的片段會傳回為[片段物件](#fragment-object)，格式與[By ID](#by-id)相同。

## 原地複製

若要建立現有片段的復本，請使用複製端點。 需要`assetId`、`newAsset.name`和`newAsset.appData`。 `newAsset.description`是選用專案。

`newAsset.appData`會識別目的地資料夾或工作區。 它必須包含至少一個`folderId`或`workspaceId`。 當兩者都提供時，`workspaceId`必須符合資料夾的工作區。

### 請求

```http
POST /rest/asset/v2/fragment/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
  "newAsset": {
    "name": "Test Fragment - 1 copy",
    "description": "Cloned fragment",
    "appData": {
      "workspaceId": "1",
      "folderId": "1364"
    }
  }
}
```

### 回應

以與[By ID](#by-id)相同的格式，將新片段傳回為[片段物件](#fragment-object)。

## 刪除

若要刪除片段，請指定其資產ID。

### 請求

```http
POST /rest/asset/v2/fragment/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

此端點會採用路徑中的片段ID，且不會定義請求內文。

### 回應

```json
{
  "success": true,
  "requestId": "2e6b#1900ab15112"
}
```

### 大量刪除

在單一請求中依ID刪除多個片段。 `assetIds`為必要項。 每個請求最多接受20個資產。

若要刪除資產（即使其他資產參考這些資產），請將`ignoreUsedBy`設為`true`。

#### 請求

```http
POST /rest/asset/v2/fragment/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ],
  "ignoreUsedBy": false
}
```

#### 回應

```json
{
  "success": true,
  "requestId": "4f8d#1900ab15123"
}
```

## 使用者

若要擷取參考片段的資產，請使用`usedby`端點。 `assetId`為必要項。 `pageIndex`、`pageSize`和`type`是選用專案。

### 請求

```http
POST /rest/asset/v2/fragment/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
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
  "requestId": "6a1c#1900ab15134",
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

傳回是否使用每個指定的片段，以及使用的位置數目(`count`)。 它不會傳回參照資產本身。 `assetIds`為必要項。 每個請求最多接受50個資產。

#### 請求

```http
POST /rest/asset/v2/fragment/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### 回應

```json
{
  "success": true,
  "requestId": "8c3e#1900ab15145",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d6a06ee4ffd32f6a36050",
      "name": "Test Fragment - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## 附註

* 大量取得和大量刪除每個請求最多接受20個資產。 使用的批次最多接受50個。
* 篩選器端點的`pageSize`的最大值為50。
* 針對可用欄位的完整結構描述，使用[端點參考](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New))。

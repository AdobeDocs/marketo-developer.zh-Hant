---
title: Marketo Engage MCP 伺服器
description: 瞭解如何將AI助理連線到Marketo Engage MCP伺服器並設定使用者端認證。
exl-id: ab446e56-6250-4af5-b03e-162991d09a5c
autotag-review: '2026-06-02T13:31:15.329Z'
TQID: 'https://experienceleague.adobe.com/PJJm7yv8HmbwMB2fsnfDCXs8zprDJK5Q5z2uiiCJRZI'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c2dbad80-0f5c-4d96-a798-2a65f93b8721
    internal-label: Assets
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
  - id: e2290edd-b061-4880-9d79-dee306cf5aa9
    internal-label: Implementation
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
source-git-commit: 65731bff35cc3480b29193e745d0d38096696787
workflow-type: tm+mt
source-wordcount: '2548'
ht-degree: 1%
---

# [!DNL Marketo Engage] MCP伺服器

模型上下文通訊協定(MCP)是一種將AI工具連線到外部服務的開放標準。 [!DNL Marketo Engage] MCP伺服器會將您的AI助理連線到[!DNL Marketo]。 使用此頁面來設定及驗證連線。 如需工具探索、可用性需求及行銷提示範例，請參閱[MCP作業與提示範例](mcp-server-operations.md)。

當您的AI工具呼叫MCP伺服器時，伺服器會使用該請求中的憑證來執行相對應的REST API呼叫。 您不需要安裝、部署或執行伺服器端軟體。

>[!IMPORTANT]
>
>模型內容通訊協定(MCP)是一種新興的開放原始碼標準，具有安全性或可靠性風險。 Adobe MCP伺服器整合和相關檔案係依「現況」提供，不提供任何形式的保證。
>將MCP使用者端或伺服器連線至Adobe產品是客戶選擇的組態，客戶需負責評估任何MCP整合的安全性和適用性。 Adobe對於因設定錯誤、誤用MCP、協力廠商實作中的漏洞，或透過啟用MCP的工作流程執行的意外動作所引起的問題，概不負責。
>為了降低風險，Adobe鼓勵您在有效使用之前在沙箱環境中測試整合，並在確認或依賴之前，仔細檢閱及驗證所有MCP啟動的動作和回應。

## 使用案例

若要尋找角色的提示，請參閱[依角色提示範例](mcp-server-operations.md#prompt-examples)。

伺服器提供存取[!DNL Marketo]資料和作業的許可權。 您的AI助理會使用傳回的資料來分析結果，或協調工作流程。 例如：

| 角色 | 目標 | 範例工作流程 |
| ---- | ---- | ---------------- |
| 行銷使用者 | 瞭解執行個體 | 檢查計畫、資料夾、頻道和潛在客戶錄製的活動。 |
| 行銷使用者 | 分析效能 | 比較已定義報告期間內的電子郵件參與情形，並準備可下載的報告。 |
| 行銷使用者 | 準備行銷資產 | 建立方案、建立受眾或準備登錄檔單以供檢閱。 |
| 管理員 | 控管共用的資產 | 在變更方案標籤、區域方案副本和多個行銷活動使用的智慧清單之前，先檢閱它們。 |
| Developer | 更新行銷活動設定 | 檢查智慧清單規則或行銷活動流程設定，並套用已核准的變更。 |
| 管理員或開發人員 | 合併跨系統的資料 | 比較行銷活動與CRM結果，或為已核准的[!DNL Slack]目的地準備潛在客戶摘要。 |

CRM存取、[!DNL Slack]傳訊和檔案產生需要在您的AI助理中使用個別的工具和許可權。 不是[!DNL Marketo] MCP伺服器提供的功能。 嘗試工作流程之前，請先探索可用的工具，並在核准變更和資料共用目的地之前，先檢閱變更。

## [!DNL Marketo Engage] MCP的功用和不功用

在連線AI工具之前，瞭解MCP的範圍有助於設定期望。

**MCP可以：**

* 透過標準REST API提供對[!DNL Marketo]資料和功能的存取
* 使用您在每個請求中提供的認證，代表您執行API呼叫
* 支援多個同時使用者，每個使用者都透過自己的憑證連線
* 自動處理OAuth權杖重新整理。 您不需要管理權杖有效期
* 在租使用者隔離的環境中操作，因此您的資料絕不會與另一個使用者的工作階段相交

**MCP不是：**

* 使用、託管或執行任何AI或機器學習模型。 AI工具會執行所有AI處理，而不是MCP
* 訓練任何資料或從中學習，包括您的客戶資料
* 產生預測、建議或決定。 決策是下遊人工智慧工具或使用者的責任
* 儲存或保留要求之間的認證、要求資料或工作階段狀態
* 需要您安裝、部署或管理任何伺服器端軟體

MCP請求與回應可包含潛在客戶層級的資料與個人資訊。 僅請求您的任務所需的欄位，並在匯出資料或與其他服務共用資料之前遵循您組織的原則。

## 先決條件

* 已啟用REST API存取的[!DNL Marketo]執行個體
* 為您的Munchkin帳戶ID啟用MCP存取
* 在[!DNL Marketo] LaunchPoint中建立API認證的管理員存取權
* MCP相容的AI使用者端，支援可串流的HTTP和自訂請求標頭
* 網路存取MCP伺服器URL： `https://marketo-mcp.adobe.io/mcp`

## 取得Marketo認證

您需要[!DNL Marketo]執行個體的下列值：

* **使用者端識別碼**
* **使用者端密碼**
* **Munchkin帳戶ID**

如果您已經擁有這些工具，請跳到[設定您的AI工具](#configure-your-ai-tool)。

### 使用者端ID和使用者端密碼

1. 前往&#x200B;**[!UICONTROL Admin]** > **[!UICONTROL LaunchPoint]**。
1. Select您的API服務。 如果您沒有這類服務，請選取&#x200B;**[!UICONTROL New]** > **[!UICONTROL New Service]**，選擇&#x200B;**[!UICONTROL Custom]**&#x200B;做為服務型別，並指派專用的API使用者。
1. Select **[!UICONTROL View Details]**&#x200B;並複製&#x200B;**[!UICONTROL Client ID]**&#x200B;和&#x200B;**[!UICONTROL Client Secret]**&#x200B;值。

### Munchkin帳戶ID

1. 前往&#x200B;**[!UICONTROL Admin]** > **[!UICONTROL Munchkin]**。
1. 複製&#x200B;**[!UICONTROL Munchkin Account ID]**。 格式為`XXX-XXX-XXX`，且符合執行個體URL的前置詞。

## 設定您的AI工具

設定會依工具而略有不同。 本節提供常用工具的連線範例。

>[!TIP]
>
>若要連線到多個[!DNL Marketo]執行個體，請在您的MCP設定中新增具有唯一名稱的個別專案： `marketo-prod`和`marketo-staging`，每個專案都有對應的認證。

>[!BEGINTABS]

>[!TAB 克勞德案頭]

### 克勞德案頭/網頁 {#claude-desktop}

Claude直接連線到裝載的MCP伺服器。 您不需要安裝Node.js、下載橋接器或編輯`claude_desktop_config.json`。

1. 前往&#x200B;**[!UICONTROL Customize]** > **[!UICONTROL Connectors]**。
1. Select **[!UICONTROL Add]** > **[!UICONTROL Add custom connector]**。
1. 輸入`https://marketo-mcp.adobe.io/mcp`，然後選取&#x200B;**[!UICONTROL Continue]**。
1. 輸入聯結器名稱，並選取&#x200B;**[!UICONTROL No sign-in]**&#x200B;作為登入方法。
1. 在&#x200B;**[!UICONTROL Other options]**&#x200B;底下，選取&#x200B;**[!UICONTROL Add extra header]**，捲動至自訂標頭……並新增每個必要的標頭：

   | 標頭 | 值 |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | 您的使用者端ID |
   | `X-Marketo-Client-Secret` | 您的使用者端密碼 |
   | `X-Marketo-Munchkin-Id` | 您的Munchkin帳戶ID |

1. 選取「**[!UICONTROL Add]**」。

對於Team和Enterprise計畫，擁有者或授權管理員必須在&#x200B;**[!UICONTROL Organization settings]** > **[!UICONTROL Connectors]**&#x200B;下新增聯結器，成員才能連線到該聯結器。 如果Claude不核准自訂標頭名稱，請聯絡Anthropic支援以請求核准。

新增聯結器後，請從聊天撰寫器中為您要使用此聯結器的每個交談啟用它。 請參閱[Claude的遠端MCP聯結器說明](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp){target="_blank"}。

>[!TAB 游標]

### 游標 {#cursor}

在`~/.cursor/mcp.json`的`mcpServers`下為您的使用者帳戶或專案目錄中的`.cursor/mcp.json`新增`marketo`專案。 保留任何現有的伺服器，並將認證預留位置取代為您的值：

```json
{
  "mcpServers": {
    "marketo": {
      "url": "https://marketo-mcp.adobe.io/mcp",
      "headers": {
        "X-Marketo-Client-Id": "YOUR-CLIENT-ID",
        "X-Marketo-Client-Secret": "YOUR-CLIENT-SECRET",
        "X-Marketo-Munchkin-Id": "YOUR-MUNCHKIN-ID"
      }
    }
  }
}
```

確認伺服器在使用者端的MCP設定中是開啟的。 請參閱[資料指標的MCP說明](https://docs.grok.com/build/agents-window/mcp){target="_blank"}。

>[!TAB 克勞德程式碼CLI]

### 克勞德程式碼(CLI) {#claude-code}

在終端機中執行以下命令，取代您的認證：

```bash
claude mcp add --transport http marketo \
  https://marketo-mcp.adobe.io/mcp \
  --header "X-Marketo-Client-Id: YOUR-CLIENT-ID" \
  --header "X-Marketo-Client-Secret: YOUR-CLIENT-SECRET" \
  --header "X-Marketo-Munchkin-Id: YOUR-MUNCHKIN-ID"
```

該命令會為目前的專案新增伺服器和您的使用者帳戶。 若要使其可在多個專案中使用，請新增`--scope user`。 若要檢查克勞德程式碼中的連線，請執行`/mcp`。 請參閱[克勞德程式碼的MCP說明](https://code.claude.com/docs/en/mcp){target="_blank"}。

指令會將提供的標頭值儲存在使用者端設定中。

>[!TAB OpenAI程式碼]

### OpenAI程式碼 {#codex}

將下列專案新增至`~/.codex/config.toml`，並保留任何現有的組態：

```toml
[mcp_servers.marketo]
url = "https://marketo-mcp.adobe.io/mcp"

[mcp_servers.marketo.env_http_headers]
X-Marketo-Client-Id = "MARKETO_CLIENT_ID"
X-Marketo-Client-Secret = "MARKETO_CLIENT_SECRET"
X-Marketo-Munchkin-Id = "MARKETO_MUNCHKIN_ID"
```

在執行程式碼處理序的環境中設定`MARKETO_CLIENT_ID`、`MARKETO_CLIENT_SECRET`和`MARKETO_MUNCHKIN_ID`。 `env_http_headers`中的值是環境變數名稱，不是認證。

開始新的Codex工作階段並執行`/mcp`以檢查連線。 請參閱[OpenAI的程式碼MCP說明](https://learn.chatgpt.com/docs/extend/mcp?surface=cli){target="_blank"}。

>[!TAB Gemini CLI]

### Gemini CLI

若要將[!DNL Marketo Engage] MCP伺服器新增至您的使用者設定，請在您的Shell環境中設定`MARKETO_CLIENT_ID`、`MARKETO_CLIENT_SECRET`和`MARKETO_MUNCHKIN_ID`。 然後執行下列命令：

```bash
gemini mcp add --transport http -s user marketo https://marketo-mcp.adobe.io/mcp \
  -H "X-Marketo-Client-Id: $MARKETO_CLIENT_ID" \
  -H "X-Marketo-Client-Secret: $MARKETO_CLIENT_SECRET" \
  -H "X-Marketo-Munchkin-Id: $MARKETO_MUNCHKIN_ID"
```

儲存的標頭值是憑證，而不是環境變數參考。 保護組態檔，且不要將它提交至版本控制。

若要改為將伺服器新增至一個專案，請省略`-s user`並從專案目錄執行命令。 若要手動設定伺服器，請在`.gemini/settings.json`或`~/.gemini/settings.json`中的`mcpServers`下新增相同的伺服器和標頭值。

重新啟動工作階段並執行`/mcp`以檢查連線。 請參閱[Gemini CLI的MCP說明](https://geminicli.com/docs/tools/mcp-server/){target="_blank"}。

>[!TAB 使用GitHub Copilot的 VS程式碼]

### VS程式碼與GitHub Copilot {#vscode}

若要使用引導式設定將伺服器新增至Copilot：

1. 在Copilot聊天工作階段中，選取Copilot介面。
1. 執行&#x200B;**[!UICONTROL Chat: Open Customizations]**，然後選取&#x200B;**[!UICONTROL MCP Servers]** > **[!UICONTROL Add Server]**。
1. 輸入伺服器名稱和`https://marketo-mcp.adobe.io/mcp`。
1. Select **[!UICONTROL HTTP]**，然後選擇&#x200B;**[!UICONTROL Global]** > **[!UICONTROL Copilot Global]**。
1. 新增三個必要的標頭：

   | 標頭 | 值 |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | `${MARKETO_CLIENT_ID}` |
   | `X-Marketo-Client-Secret` | `${MARKETO_CLIENT_SECRET}` |
   | `X-Marketo-Munchkin-Id` | `${MARKETO_MUNCHKIN_ID}` |

1. 在執行VS Code或遠端主機的環境中設定三個環境變數。
1. 儲存設定，並啟動新的Copilot工作階段。

檢閱任何伺服器信任提示。 然後要求Copilot列出可用的[!DNL Marketo]個管道，以驗證連線。

若要在不使用引導式設定的情況下設定伺服器，請在`~/.copilot/mcp-config.json`中將此專案新增至`mcpServers`，如果您設定`COPILOT_HOME`，則在`$COPILOT_HOME/mcp-config.json`中新增此專案。 保留任何現有的伺服器：

```json
{
  "mcpServers": {
    "marketo": {
      "type": "http",
      "url": "https://marketo-mcp.adobe.io/mcp",
      "tools": ["*"],
      "headers": {
        "X-Marketo-Client-Id": "${MARKETO_CLIENT_ID}",
        "X-Marketo-Client-Secret": "${MARKETO_CLIENT_SECRET}",
        "X-Marketo-Munchkin-Id": "${MARKETO_MUNCHKIN_ID}"
      }
    }
  }
}
```

原生Copilot設定使用`mcpServers`和`${MARKETO_CLIENT_ID}`參考。 編輯器管理的檔案（例如`.vscode/mcp.json`）使用單獨的`servers`格式和`${env:MARKETO_CLIENT_ID}`參考。 Copilot設定不會直接讀取這些檔案；只能轉送符合條件的定義。 請勿混用這兩種格式。 請參閱[VS程式碼的MCP組態說明](https://code.visualstudio.com/docs/agents/reference/mcp-configuration){target="_blank"}。

>[!TAB Copilot Studio]

### Copilot Studio

在新增MCP工具之前，開啟代理程式的產生式協調流程。 使用自訂聯結器來定義所有三個必要的[!DNL Marketo]標題。 MCP上線精靈的單一API金鑰標頭未提供所有三個值。

在您的代理程式的&#x200B;**[!UICONTROL Tools]**&#x200B;頁面上，選取&#x200B;**[!UICONTROL Add a tool]** > **[!UICONTROL New tool]** > **[!UICONTROL Custom connector]**。 在Power Apps中，建立自訂聯結器並使用&#x200B;**[!UICONTROL Swagger editor]**&#x200B;輸入下列定義：

```yaml
swagger: '2.0'
info:
  title: Marketo MCP Server
  description: Connect to the Marketo MCP server.
  version: 1.0.0
host: marketo-mcp.adobe.io
basePath: /
schemes:
  - https
paths:
  /mcp:
    post:
      summary: Marketo MCP Server
      description: Invoke the Marketo MCP server.
      operationId: InvokeServer
      x-ms-agentic-protocol: mcp-streamable-1.0
      parameters:
        - name: X-Marketo-Client-Id
          in: header
          description: Client ID.
          type: string
          required: true
        - name: X-Marketo-Client-Secret
          in: header
          description: Client secret.
          type: string
          required: true
        - name: X-Marketo-Munchkin-Id
          in: header
          description: Munchkin ID.
          type: string
          required: true
      responses:
        '200':
          description: Immediate Response
securityDefinitions: {}
security: []
```

儲存或更新聯結器，然後返回Copilot Studio。 將聯結器新增至代理程式，並開啟聯結器的&#x200B;**[!UICONTROL Inputs]**&#x200B;區段。 將每個標頭新增為輸入，並從連線或受控制的Power Fx運算式提供其值。 請勿在OpenAPI定義和代理程式指示中包含認證。

如果您更新現有聯結器的OpenAPI定義，請移除並在使用該聯結器的每個代理程式中重新新增聯結器。 代理程式必須先重新整理其聯結器輸入，變更才可使用。

>[!IMPORTANT]
>
>Copilot Studio自訂標頭支援以`X-`開頭的轉送標頭名稱發生問題。 確認所有三個確切的Marketo標題名稱都可到達伺服器。 如果標題未轉寄，請聯絡Microsoft支援；請勿重新命名，因為Marketo MCP伺服器需要這些名稱。

請參閱[Microsoft的說明，瞭解如何將代理程式連線到現有的MCP伺服器](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent){target="_blank"}以及[在Copilot Studio](https://microsoft.github.io/mcscatblog/posts/mcp-custom-headers/){target="_blank"}中新增自訂標頭到MCP聯結器。

>[!TAB Glean]

### Grean {#glean}

若要新增`https://marketo-mcp.adobe.io/mcp`，請遵循[Glean的MCP伺服器安裝說明](https://docs.glean.com/administration/tools/connect-remote-mcp-servers-to-glean){target="_blank"}。 請先檢查&#x200B;**[!UICONTROL Connectors]**&#x200B;目錄。 若為自訂或未列出的伺服器，請使用&#x200B;**[!UICONTROL Admin console]** > **[!UICONTROL Platform]** > **[!UICONTROL Tools]** > **[!UICONTROL Import tools from MCP server]**。

[Glean支援團隊必須在下方設定自訂標頭](https://docs.glean.com/administration/tools/mcp-custom-headers){target="_blank"}。 在您的支援請求中包含伺服器名稱、URL和必要的標頭名稱，並協調認證值的安全處理。 僅標準API金鑰連線無法提供所有三個標頭。

| 標頭 | 值 |
| ------ | ----- |
| `X-Marketo-Client-Id` | 您的使用者端ID |
| `X-Marketo-Client-Secret` | 您的使用者端密碼 |
| `X-Marketo-Munchkin-Id` | 您的Munchkin帳戶ID |

在Glean確認標題作用中後，請先以唯讀請求測試連線，再將工具提供給其他使用者使用。

>[!TAB 其他工具]

### 其他工具 {#other-tools}

Adobe主控[!DNL Marketo] MCP伺服器，並在公用URL中公開。 任何透過可串流的HTTP傳輸支援遠端伺服器的MCP使用者端都會連線至該使用者端。
支援直接遠端HTTP連線的使用者端不需要橋接器或本機安裝的伺服器軟體。 如果您的工具未在上方列出，請使用下方的連線詳細資料來手動設定。

**連線詳細資料：**

| 設定 | 值 |
| ------- | ----- |
| 傳輸 | HTTP （可串流HTTP） |
| 伺服器URL | `https://marketo-mcp.adobe.io/mcp` |

**驗證標頭：**

連同每個請求一起傳送全部三個標頭。 您在其中輸入伺服器URL和標題取決於您的工具，因此請參閱其MCP檔案。

| 標頭 | 值 |
| ------ | ----- |
| `X-Marketo-Client-Id` | 您的使用者端ID |
| `X-Marketo-Client-Secret` | 您的使用者端密碼 |
| `X-Marketo-Munchkin-Id` | 您的Munchkin帳戶ID |

如果您的工具接受JSON設定，請從[Cursor](#cursor)或[VS Code](#vscode)範例開始，並調整金鑰和環境變數語法以符合您工具的結構描述。

>[!ENDTABS]

連線之後，請要求您的AI助理使用[!DNL Marketo] MCP伺服器列出可用的通道，而不變更任何資料。 檢查工具呼叫及其回應，確認要求使用預期的伺服器，並在沒有連線或驗證錯誤的情況下傳回資料。

## 可用的作業 {#available-operations}

使用連線的助理來探索目前的工具，而不依賴固定的命令清單。 請參閱[探索可用的作業](mcp-server-operations.md#supported-operations)，以取得探索提示和使用者端認證限制。

如需涵蓋方案、行銷活動、對象、表單及報表的工作導向範例，請參閱[提示範例](mcp-server-operations.md#prompt-examples)。

## 疑難排解

| 錯誤 | 原因 | 修正 |
| ------- | ------- | ----- |
| 「未提供Marketo認證」 | 遺失一或多個`X-Marketo-Client-Id`、`X-Marketo-Client-Secret`或`X-Marketo-Munchkin-Id`。 | 確認您的設定中存在所有Marketo使用者端認證標頭。 |
| 「401未獲授權」 | 您的認證遺失、無效或過期。 若使用Marketo使用者端憑證，使用者端ID或使用者端密碼不正確。 若使用IMS權杖，該權杖無效或過期。 | 驗證驗證方法的認證。 若要取得使用者端認證，請在&#x200B;**[!UICONTROL Admin]** > **[!UICONTROL LaunchPoint]**&#x200B;中重新檢查&#x200B;**[!UICONTROL Client ID]**&#x200B;和&#x200B;**[!UICONTROL Client Secret]**。 針對IMS權杖，產生新權杖並更新`Authorization`標頭。 |
| 「403禁止存取」 | 您的認證有效，但您的[!DNL Marketo]執行個體未啟用MCP存取。 | 請連絡您的[!DNL Marketo] MCP管理員，為您的Munchkin帳戶ID啟用MCP存取權。 |
| 「請求太多」（速率限制） | 您在短時間內傳送過多請求，或同時傳送過多請求，且已達您的[!DNL Marketo]執行個體的API限制。 | 減少您一次傳送的頻率與要求數，並在重試之前等候一小段時間。 使用專用的API使用者來追蹤及管理您的配額。 |
| 連線逾時或已拒絕 | 無法從您的網路連線MCP伺服器。 | 確認您可以從您的環境連線到伺服器URL。 檢查VPN需求（如果適用）。 |
| 工具呼叫傳回空白結果 | API使用者缺少請求資產型別的許可權。 | 請要求您的[!DNL Marketo]管理員檢閱API使用者角色和許可權。 |

## 安全性考量

>[!IMPORTANT]
>
>在[!DNL Marketo]中使用只有您工作所需許可權的專用API使用者。 請勿重複使用管理員認證來存取API。

* **每個要求的認證。** 使用者端ID、使用者端密碼和Munchkin ID會隨著每個要求以HTTP標頭傳輸。 伺服器不會儲存客戶認證。
* **多租使用者隔離。** 每個請求都使用自己的認證集。 您的資料不會與任何其他使用者的工作階段相交。
* **Munchkin ID允許清單。** 伺服器只接受已核准[!DNL Marketo]執行個體的要求。 使用未經授權的Munchkin ID的請求會以403錯誤遭到拒絕。
* **API速率限制。** MCP伺服器繼承[!DNL Marketo]執行個體的API速率限制。 使用專用的API使用者來追蹤及管理配額消耗。
* **讓認證不受版本控制。** 使用使用者端支援的機密處理或環境變數語法。 語法因使用者端而異，而且安裝命令中的Shell擴充仍可將常值認證儲存至組態檔。 保護個人組態檔與存放庫檔案。

## 治理和資料保留

### 認證處理

* 此服務不會儲存客戶認證，而使用者端會根據要求提供認證，這有助於限制服務內認證的洩露情形。

### API互動模型

* 代理程式使用：代理程式會使用MCP伺服器來叫用支援的Marketo API。
* 驗證模型校準：此服務使用針對Marketo API記錄的相同外部API驗證模型。

### 驗證和授權

* 最低許可權：有效許可權繼承自指派給客戶LaunchPoint服務的僅限Marketo API的使用者，以在客戶的Marketo設定中啟用最低許可權管理。
* 無伺服器端權杖持續性：此服務會繼續避免在伺服器端儲存客戶憑證或權杖。  

### 記錄與監視

* 安全性記錄：結構化JSON記錄會透過Fluent Bit路由至Splunk，並具備敏感資料遮罩和其他篩選功能，以支援法規遵循需求。
* 稽核支援：這些控制項可支援持續監控服務可用性、安全性相關事件和作業品質。
* 無伺服器端密碼儲存： MCP部署不會儲存客戶認證，使用者端必須根據要求提供認證。
* 權杖處理：存取權杖為短期性，權杖回應會標籤為no-store，而權杖會透過標準授權機制（而非查詢字串傳輸）被接受。
* 角色型營運存取：管理部署存取許可權會透過Adobe基礎結構角色和群組型控制項進行管理，而資料平面許可權會繼承自客戶的Marketo API使用者設定。
* 稽核和可觀察性：已啟用安全性記錄、遮罩、監視和警示，以支援調查、服務健康情況追蹤和作業監督。

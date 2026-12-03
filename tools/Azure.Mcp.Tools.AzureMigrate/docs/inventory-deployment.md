# Deploying the Azure Catalyst tools to Azure App Service (Microsoft tenant)

This guide hosts the Azure MCP Server on Azure App Service (Linux) in the Microsoft corporate tenant
(`72f988bf-86f1-41af-91ab-2d7cd011db47`) and exposes only the eight Azure Catalyst tools:

| Tool | Purpose |
|---|---|
| `azure_catalyst_inventory_createorupdate` | Creates (or reuses) the caller's inventory session on the Azure Migrate Discovery Service and returns an `azcopy` command containing a write-only upload SAS URL. The plugin exposes the URL and command so the user can copy their local CSV to storage. Reupload or refresh invokes the same session again with `text-only=false` for a fresh upload URL. With `--text-only` (requires `--session-id` and `--message`), it updates an existing inventory from the message alone (Discovery Service invoke `inputType: Text`, no session PUT) and returns no upload command. |
| `azure_catalyst_inventory_status` | Tracks the inventory operation started by create-or-update. Each call waits briefly for it to complete (or returns at once with `no-wait`); the agent repeats the call with the same session and operation until it completes. |
| `azure_catalyst_inventory_wait` | Waits quietly, for up to a few minutes per call, for the inventory operation, when the latest inventory result asks for it. |
| `azure_catalyst_inventory_export` | Returns a read-only download URL and an `azcopy` command for an output of a finished inventory: the refined inventory (`output=refined`, the default; Discovery Service `artifacts=external`) or the offline zip (`output=offline`; `artifacts=internal`). |
| `azure_catalyst_businesscase_create` | Starts a business case from the user's inventory: a machine assessment from the collector ZIP (`inventory-sas-uri`) for a target region, then the HA skill on the Discovery Service and the business case evaluation. Returns at once with the `nextStatusParameters` for the status tool. The assessment calls go through `IAssessmentService`, which calls the Assessment Service with the caller's token. |
| `azure_catalyst_businesscase_status` | Moves the business case to its next stage and returns its state, and the ROI report when it finishes. |
| `azure_catalyst_businesscase_wait` | Waits quietly, for up to a few minutes per call, for the business case, when the latest business case result asks for it. |
| `azure_catalyst_session_archive` | Archives the user's current inventory and business case sessions so the next ones start fresh. Called only when the user asks. |

## How authentication works

```
MCP client ──(user token, aud = MCP app)──▶ Azure MCP Server (App Service) ──(same token, unchanged)──▶ Discovery Service /mcprestapi
```

- The MCP server validates the inbound Entra ID token (`AzureAd__*` settings).
- The inventory tools forward the **same** bearer token to the Discovery Service. No On-Behalf-Of exchange happens,
  so the MCP server's app registration must be the audience the Discovery Service accepts.
- Tokens and SAS query strings are never logged.
- The Discovery Service endpoint defaults to `DiscoveryServiceApi.BaseUrl` and can be overridden with
  `AZUREMIGRATE_DS_BASE_URL`.
- The business case tools forward the same bearer token to the Assessment Service
  (`/businessCaseRestApi/machineAssessmentsFromZip`, api-version `2022-01-05-preview`). The endpoint defaults to
  Stamp03 and can be overridden with `AZUREMIGRATE_ASSESSMENT_SERVICE_URL`; the workspace id defaults to
  `azure-migrate-mcp` and can be overridden with `AZUREMIGRATE_ASSESSMENT_WORKSPACE_ID`. Create and status calls must
  use the same workspace id.

## Prerequisites

- Azure CLI signed in to the Microsoft tenant: `az login --tenant 72f988bf-86f1-41af-91ab-2d7cd011db47`.
- A subscription in the Microsoft tenant where you can create a resource group and an App Service.
- .NET SDK matching `global.json` (to publish the server).
- An Entra ID app registration in the Microsoft tenant (`<MCP_APP_ID>`) that:
  - exposes the delegated scope `Mcp.Tools.ReadWrite` (Application ID URI `api://<MCP_APP_ID>`);
  - is configured on the Discovery Service as the MCP audience (`Aad.Mcp.Audience = <MCP_APP_ID>`,
    `Aad.Mcp.RequiredScope = Mcp.Tools.ReadWrite`);
  - pre-authorizes every client that will call the MCP server for the scope, and those client app IDs are in the
    Discovery Service allow-list (`Aad.Mcp.AllowedCallerAppIds`), for example Visual Studio Code
    `aebc6443-996d-45c2-90f0-388ff96faa56` or Azure CLI `04b07795-8ddb-461a-bbee-02f9e1bf7b46`.

## 1. Set variables

```powershell
$tenant  = "72f988bf-86f1-41af-91ab-2d7cd011db47"
$sub     = "<SUBSCRIPTION_ID>"
$rg      = "<RESOURCE_GROUP>"
$loc     = "eastus2"
$plan    = "<APP_SERVICE_PLAN>"
$app     = "<WEB_APP_NAME>"          # becomes https://<WEB_APP_NAME>.azurewebsites.net
$mcpApp  = "<MCP_APP_ID>"

az account set --subscription $sub
```

## 2. Create the App Service

```powershell
az group create -n $rg -l $loc
az appservice plan create -g $rg -n $plan --is-linux --sku P0v3
az webapp create -g $rg -p $plan -n $app --runtime "DOTNETCORE:9.0"
az webapp config set -g $rg -n $app --always-on true
az webapp update -g $rg -n $app --https-only true
```

The published server is self-contained, so the runtime stack only provides the Linux host.

## 3. Configure app settings

```powershell
az webapp config appsettings set -g $rg -n $app --settings `
  ASPNETCORE_URLS="http://0.0.0.0:8080" `
  WEBSITES_PORT="8080" `
  ASPNETCORE_FORWARDEDHEADERS_ENABLED="true" `
  AZURE_MCP_DANGEROUSLY_ENABLE_FORWARDED_HEADERS="true" `
  AZURE_MCP_COLLECT_TELEMETRY="false" `
  AzureAd__Instance="https://login.microsoftonline.com/" `
  AzureAd__TenantId="$tenant" `
  AzureAd__ClientId="$mcpApp" `
  AzureAd__Audiences__0="$mcpApp" `
  AzureAd__Audiences__1="api://$mcpApp"
```

- The forwarded-headers settings are required because App Service terminates TLS in front of the app; without them
  the server advertises `http://` URLs in its OAuth protected resource metadata.
- Optional: `AZUREMIGRATE_INVENTORY_SKILL_TYPE` overrides the Discovery Service skill type (default `Discovery`).
- Optional: `AZUREMIGRATE_HA_SKILL_TYPE` overrides the Discovery Service skill type used for the HA session (default `HA`).
- Optional: `AZUREMIGRATE_HA_MOCK` (default on) mocks the HA step until the HA skill is deployed: the business case tools use a
  `ha-mock-*` session without calling the Discovery Service and finish the business case from the HA evaluate result. Set it
  to `false` to call the Discovery Service.
- Optional: `AZUREMIGRATE_DS_BASE_URL` points the inventory tools at a different Discovery Service, for example
  another stamp or a local OneBox.
- Leave `AZMIGRATE_INVENTORY_WIDGET_DOMAINS` unset for this plugin's SAS URL upload flow. See
  [Inventory uploads and reads through SAS URLs](#7-inventory-uploads-and-reads-through-sas-urls).

## 4. Set the startup command

```powershell
az webapp config set -g $rg -n $app --startup-file `
  "chmod +x /home/site/wwwroot/azmcp && /home/site/wwwroot/azmcp server start --transport http --tool azure_catalyst_inventory_createorupdate --tool azure_catalyst_inventory_status --tool azure_catalyst_inventory_wait --tool azure_catalyst_inventory_export --tool azure_catalyst_businesscase_create --tool azure_catalyst_businesscase_status --tool azure_catalyst_businesscase_wait --tool azure_catalyst_session_archive --outgoing-auth-strategy UseHostingEnvironmentIdentity"
```

- `--tool` limits the server to the eight Azure Catalyst tools.
- `--outgoing-auth-strategy UseHostingEnvironmentIdentity` avoids the default On-Behalf-Of setup; the tools
  forward the caller's token themselves and do not use the hosting identity.

## 5. Publish and deploy

From the repository root:

```powershell
$out = "$env:TEMP\azmcp-linux"
dotnet publish servers\Azure.Mcp.Server\src\Azure.Mcp.Server.csproj -c Release -r linux-x64 --self-contained -o $out
Compress-Archive -Path "$out\*" -DestinationPath "$env:TEMP\azmcp-linux.zip" -Force
az webapp deploy -g $rg -n $app --src-path "$env:TEMP\azmcp-linux.zip" --type zip
```

## 6. Verify

```powershell
$url = "https://$app.azurewebsites.net"

# Without a token the server must reject the call.
curl.exe -s -o NUL -w "%{http_code}`n" -X POST "$url/" -H "Content-Type: application/json" -d "{}"   # expect 401

# With a user token for the MCP app, list the tools.
$token = az account get-access-token --scope "api://$mcpApp/Mcp.Tools.ReadWrite" --query accessToken -o tsv
curl.exe -s -X POST "$url/" -H "Authorization: Bearer $token" -H "Content-Type: application/json" `
  -H "Accept: application/json, text/event-stream" `
  -d '{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"tools/list\"}'
```

The second call requires Azure CLI to be pre-authorized on `<MCP_APP_ID>`. The response should list only
the eight `azure_catalyst_*` tools in the table above.

## 7. Inventory uploads and reads through SAS URLs

The plugin exposes SAS URLs instead of an inventory upload widget. For a file-based create or update, it shows the
complete upload SAS URL (from `uploadUrl` if present, otherwise the destination in `uploadCommand`) and the returned
AzCopy command. The user replaces only the local file path and runs the command on their machine to copy their CSV
to storage within the returned upload window and size limit. Opening a SAS URL in a browser is not an upload.
The CSV does not pass through chat. The agent tracks the returned operation until it completes.

For reupload, replacement or refresh, the agent invokes create-or-update again with the same `sessionId` and
`text-only=false`, then exposes the fresh upload SAS URL and command so the user can copy the CSV again.
It waits for completion before using the updated inventory.

Every read of inventory contents uses a fresh `output=refined` export's `downloadUrl`, not cached CSV content or a
status summary. The host needs an authorized URL-reading capability to fetch that URL; these plugin manifests do
not add one. If reading is unavailable, the agent reports that limitation instead of claiming to have read the CSV.
Assessments and business cases use the `downloadUrl` from an `output=offline` export as `inventory-sas-uri`.
After an inventory change or URL expiry, export again. Never edit or invent SAS URLs.

Upload SAS URLs are write-only; export SAS URLs are read-only and can refer to a different artifact.
They cannot be used interchangeably, and plugin metadata cannot change their permissions.

Leave `AZMIGRATE_INVENTORY_WIDGET_DOMAINS` unset on the server. If previously enabled, remove it:

```powershell
az webapp config appsettings delete -g $rg -n $app --setting-names AZMIGRATE_INVENTORY_WIDGET_DOMAINS
```

The plugin no longer binds create-or-update to an upload UI resource. Disabling the server setting is also necessary
to stop server-supplied upload widget metadata and widget-specific instructions; plugin metadata alone does not
change server behavior. Repackage and publish the plugin, then start a new chat to avoid cached tool metadata.
In `tools/list`, verify create-or-update no longer advertises the inventory upload `ui.resourceUri`.

### Separate Azure Catalyst for AzCopilot installation

Use the same manifest format as the working plugin, but package the `AzCopilot` variant. It has a separate app ID
and connector ID, is named **Azure Catalyst for AzCopilot**, and rejects the existing
`azmcp-cowork-stampv1.azurewebsites.net` endpoint. Do not update or replace the existing Cowork installation.

Create a separate web app before packaging, using the existing app as the configuration source. Azure App Service
[built-in cloning](https://learn.microsoft.com/azure/app-service/app-service-web-app-cloning) does not support Linux
apps. For a Linux source, create an app on a compatible Linux plan and deploy the same published server artifact;
do not build this plugin-only branch as a replacement for the deployed inventory server.
Copy the source's applicable app settings, connection strings, runtime/startup configuration, authentication and
access restrictions. Remove only `AZMIGRATE_INVENTORY_WIDGET_DOMAINS` from the destination app settings.
Check app-specific hostnames and authentication redirect URLs for the new host. Managed identities, role assignments,
custom domains, certificates, private endpoints and deployment credentials do not automatically transfer to a new app.
Configure any required equivalents without changing the source app.

From an authenticated Azure CLI terminal, remove and verify the setting on the **new** app only:

```powershell
$newApp = "<NEW_AZCOPILOT_WEB_APP_NAME>"
$newRg = "<NEW_APP_RESOURCE_GROUP>"
$newSubscription = "<SUBSCRIPTION_ID>"
if ($newApp -eq "azmcp-cowork-stampv1") { throw "Do not modify the Cowork app." }
az webapp config appsettings delete --subscription $newSubscription -g $newRg -n $newApp `
  --setting-names AZMIGRATE_INVENTORY_WIDGET_DOMAINS --output none
if ($LASTEXITCODE -ne 0) { throw "Failed to remove the destination widget setting." }
az webapp config appsettings list --subscription $newSubscription -g $newRg -n $newApp `
  --query "[?name=='AZMIGRATE_INVENTORY_WIDGET_DOMAINS'].name" --output json
# Expected: []
```

Verify the new server as in step 6, including authenticated `tools/list` with no inventory upload UI resource.
Then run the existing packaging script from a Windows PowerShell environment with System.Drawing support:

```powershell
.\tools\Azure.Mcp.Tools.AzureMigrate\plugin\scripts\package.ps1 `
  -Variant AzCopilot -McpUrl "https://<NEW_AZCOPILOT_WEB_APP_HOSTNAME>/"
```

If the working plugin uses an OAuth vault registration, supply `-AuthReferenceId` for a registration valid for the
new endpoint; do not silently switch an authenticated plugin to `None`. The command produces
`plugin/out/AzCopilot/cowork.zip` using the existing connector manifest format, plus `app.zip` for the declarative-agent
format. Install the same package type that worked in Azure Copilot as a **new plugin**. The `cowork.zip` filename
identifies the package format, not a requirement to overwrite the Cowork plugin.

## 8. Optional: let a card read a blob in the browser (CORS `GET`)

A card (MCP Apps widget) that reads a SAS URL itself, for example to preview the business case `ROI.md` without the
MCP server downloading it, needs `GET` in the storage CORS rule. The SAS URL/AzCopy upload flow in step 7 does not
require browser CORS.

Why a link works but the card's `fetch` does not:

| Who sends the `GET` to the SAS URL | CORS check |
|---|---|
| User clicks a download link (browser opens or saves the file) | None. Navigation is not subject to CORS. |
| MCP server (`HttpClient`) | None. CORS exists only in browsers. |
| Card JavaScript (`fetch(sasUrl)`) | Yes. The response must carry `Access-Control-Allow-Origin` for the card's origin. |

The SAS token authorizes the request at storage; CORS only decides whether the browser hands the response to the
card's script. A plain `GET` has no preflight, but storage adds `Access-Control-Allow-Origin` only when a CORS rule
matches both the origin and the method, so without `GET` in the rule the card gets a CORS error even though the blob
was served. Each method must be listed; the rule is matched per method.

For the end-to-end flow of a business case card that previews `ROI.md` this way, see
[sequence diagram 01](sequence-diagrams/01-business-case-roi-client-preview.md).

Rule on each storage account the card reads from (Blob service):

- Allowed origins: `https://*.widget-renderer.usercontent.microsoft` (keep it scoped; do not use `*`)
- Allowed methods: `GET`, `HEAD`, `OPTIONS` (`HEAD` is optional, to read the size before downloading)
- Allowed headers: `x-ms-blob-type`, `content-type` (or `*`)

The card must also list the storage origin in its CSP connect domains, and the plugin package must list the MCP
server host and storage host in `validDomains` (hostnames only, without `https://`).

Verify the rule with the card's real origin (each plugin gets its own `cowork-<hash>` subdomain):

```powershell
$origin = "https://cowork-<hash>.widget-renderer.usercontent.microsoft"
$r = Invoke-WebRequest -Uri "<SAS_URL>" -Headers @{ Origin = $origin } -SkipHttpErrorCheck
$r.StatusCode; $r.Headers['Access-Control-Allow-Origin']   # 200 and the origin echoed back
```

## Troubleshooting

| Symptom | Check |
|---|---|
| `401` from the MCP server with a token | Token audience must be `<MCP_APP_ID>` or `api://<MCP_APP_ID>` and the tenant must match `AzureAd__TenantId`. |
| Card shows a CORS error reading a SAS URL, but the same link downloads fine | The storage CORS rule lacks `GET` for the widget origin (step 8). |
| Tool returns `401`/`403` from the Discovery Service | The client app ID is missing from `Aad.Mcp.AllowedCallerAppIds`, or the token lacks `Mcp.Tools.ReadWrite`. |
| Create reports an existing session | The user already has an active session for the skill type; the tool reuses it. |
| App fails to start | Run `az webapp log tail -g $rg -n $app`; confirm the startup command and that `azmcp` is in `/home/site/wwwroot`. |

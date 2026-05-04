# Automation Pipelines

This repository contains pipelines to automate interactions with SonarQube.

## PAT Rotation Pipeline

The `azure-pipelines.yml` pipeline automates the rotation of an Azure DevOps Personal Access Token (PAT) used by SonarQube for its ADO integration. When triggered, it:

1. Obtains an Entra ID access token using a stored refresh token
2. Creates a new PAT (`rotation-test-code-read-write`, code read/write scope, 180-day expiry)
3. Updates the SonarQube ALM integration with the new token via `api/alm_settings/update_azure`
4. Revokes the old PAT

### Prerequisites

- **Azure DevOps organization:** `mysqe-org`
- **SonarQube Server** with an existing Azure DevOps ALM integration (key: `mysqe-org`)
- **SonarQube admin token** with permission to call `api/alm_settings/update_azure`
- **Entra ID (Azure AD) app registration** — see setup below

### Entra ID App Registration

The ADO PAT Lifecycle Management API requires Entra ID bearer tokens (it does not accept PAT-based authentication). You need an app registration configured for delegated access.

1. Go to [Azure Portal > App registrations](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade) and create a new registration:
   - **Name:** e.g., `ado-pat-rotation`
   - **Supported account types:** Single tenant
   - **Redirect URI:** `http://localhost` (Web)

2. Under **API permissions**, add a delegated permission:
   - API: `Azure DevOps` (`499b84ac-1321-427f-aa17-267ca6975798`)
   - Permission: `vso.pats_manage` (Manage personal access tokens)
   - Grant admin consent for your tenant

3. Under **Certificates & secrets**, create a client secret. Note the **value** — this becomes `ENTRA_CLIENT_SECRET`.

4. Note the **Application (client) ID** (`ENTRA_CLIENT_ID`) and **Directory (tenant) ID** (`ENTRA_TENANT_ID`) from the app's Overview page.

### Generate the Initial Refresh Token

You need a one-time interactive login to obtain a refresh token. Use the following steps:

1. Open a browser and navigate to (replace `{TENANT_ID}` and `{CLIENT_ID}`):

   ```
   https://login.microsoftonline.com/{TENANT_ID}/oauth2/v2.0/authorize?client_id={CLIENT_ID}&response_type=code&redirect_uri=http://localhost&scope=499b84ac-1321-427f-aa17-267ca6975798/.default offline_access
   ```

2. Sign in with the Azure DevOps user account that owns the PATs to be managed.

3. After consent, you will be redirected to `http://localhost?code=...`. Copy the `code` parameter value from the URL.

4. Exchange the authorization code for tokens:

   ```bash
   curl -s -X POST \
     "https://login.microsoftonline.com/{TENANT_ID}/oauth2/v2.0/token" \
     -d "client_id={CLIENT_ID}" \
     -d "client_secret={CLIENT_SECRET}" \
     -d "code={AUTHORIZATION_CODE}" \
     -d "redirect_uri=http://localhost" \
     -d "grant_type=authorization_code" \
     -d "scope=499b84ac-1321-427f-aa17-267ca6975798/.default offline_access" \
     | jq .
   ```

5. The response contains `access_token` and `refresh_token`. Save the `refresh_token` value — this becomes `ENTRA_REFRESH_TOKEN`.

> **Note:** For confidential clients (apps with a client secret), Entra ID does not rotate refresh tokens on use by default. The stored refresh token will remain valid as long as it is used before it expires (typically 90 days of inactivity). Running the pipeline at least once every 90 days keeps the token alive. If the token expires, repeat the steps above to generate a new one.

### Variable Group Setup

Create a variable group named **`pat-rotation`** in your ADO project:

1. Go to **Pipelines > Library > + Variable group**
2. Name it `pat-rotation`
3. Add the following variables:

   | Variable | Value | Secret? |
   |---|---|---|
   | `ENTRA_TENANT_ID` | Your Entra tenant ID | No |
   | `ENTRA_CLIENT_ID` | App registration client ID | No |
   | `ENTRA_CLIENT_SECRET` | App registration client secret | Yes |
   | `ENTRA_REFRESH_TOKEN` | Refresh token from the step above | Yes |
   | `SQ_URL` | SonarQube server URL (no trailing slash, e.g., `https://sonarqube.example.com`) | No |
   | `SQ_TOKEN` | SonarQube admin token | Yes |

4. Click Pipeline permissions tab.
5. Use the + sign and select the pipeline that will use the group.
5. Save the variable group.

### Running the Pipeline

The pipeline has no automatic trigger. To run it:

1. Go to **Pipelines** in Azure DevOps
2. Select the pipeline
3. Click **Run pipeline**

It is recommended to run this pipeline on a regular schedule (e.g., every 90 days) to keep the ADO PAT fresh. You can add a [scheduled trigger](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/scheduled-triggers) if needed.

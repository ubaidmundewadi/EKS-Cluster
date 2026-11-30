# Amazon Quick -- Custom Clothing Sales Agent with SharePoint Integration

**End-to-end implementation guide \| AWS + Microsoft 365 + Amazon
Quick**

> This guide documents the implementation discussed in this project.
> Replace all environment-specific values with your own before
> publishing. Never commit client secrets, private keys, certificates,
> or access tokens to GitHub.

## 1. Solution architecture

``` text
Microsoft 365 / SharePoint Online
              |
              v
       Microsoft Entra ID
    QuickSharePointServiceAuth
              |
       Certificate-based auth
              |
              v
           AWS KMS
              |
              v
         Amazon Quick
              |
              v
      SharePoint Knowledge Base
              |
              v
       Clothing Sales Space
              |
              v
       Clothing Sales Agent
              |
              v
           End users
```

### Components

  -----------------------------------------------------------------------
  Component                           Purpose
  ----------------------------------- -----------------------------------
  AWS KMS asymmetric key              Signs authentication assertions
                                      used by the integration

  Main Entra application              Authenticates Amazon Quick to
                                      SharePoint

  Temporary permission-granter        Grants the main application access
  application                         to individual SharePoint sites

  SharePoint Online                   Stores product catalogues, pricing,
                                      policies and other business
                                      documents

  Amazon Quick Knowledge Base         Indexes and retrieves SharePoint
                                      content

  Amazon Quick Space                  Groups the Knowledge Base and
                                      related resources

  Amazon Quick Agent                  Uses the Space to answer sales
                                      questions
  -----------------------------------------------------------------------

## 2. Prerequisites

-   An AWS account with Amazon Quick enabled.
-   Administrator access to the Amazon Quick account.
-   A Microsoft 365 tenant with SharePoint Online.
-   Microsoft Entra permissions sufficient to register applications and
    grant admin consent.
-   AWS CLI installed and configured.
-   OpenSSL installed.
-   Python 3 installed.

Check local tools:

``` bash
aws --version
openssl version
python3 --version
```

Check the active AWS identity and account:

``` bash
aws sts get-caller-identity
```

Ensure the AWS CLI is configured for the same AWS account and Region
used by Amazon Quick.

## 3. Create an AWS KMS asymmetric signing key

Amazon Quick uses an asymmetric AWS KMS key for signing. The private key
remains in KMS; the public key is used to create a certificate for
Microsoft Entra ID.

In AWS Console:

1.  Open **Key Management Service (KMS)**.
2.  Select **Customer managed keys** → **Create key**.
3.  Select **Asymmetric**.
4.  Select **Sign and verify**.
5.  Select **RSA_2048**.
6.  Create the key and optionally assign an alias such as
    `quick-sharepoint-service-auth`.
7.  Copy the key ARN.

Set the values in your terminal:

``` bash
export AWS_REGION="us-east-1"
export KMS_KEY_ARN="YOUR_CURRENT_KMS_KEY_ARN"
```

**Important:** Use the KMS key from the AWS account that hosts your
Amazon Quick environment. Do not reuse a key ARN from another AWS
account.

### 3.1 Export the KMS public key

On macOS:

``` bash
aws kms get-public-key \
  --key-id "$KMS_KEY_ARN" \
  --region "$AWS_REGION" \
  --output text \
  --query PublicKey | base64 -D > public_key.der
```

On Linux:

``` bash
aws kms get-public-key \
  --key-id "$KMS_KEY_ARN" \
  --region "$AWS_REGION" \
  --output text \
  --query PublicKey | base64 --decode > public_key.der
```

Convert the DER public key to PEM:

``` bash
openssl rsa \
  -pubin \
  -inform DER \
  -in public_key.der \
  -outform PEM \
  -out kms_public_key.pem
```

### 3.2 Create a certificate containing the KMS public key

Create a temporary local key pair for signing the certificate:

``` bash
openssl genrsa -out temp_private_key.pem 2048
```

Create a certificate signing request:

``` bash
openssl req -new \
  -key temp_private_key.pem \
  -out cert.csr \
  -subj "/CN=QuickSharePointServiceAuth/O=YourOrganization/C=IN"
```

Create the certificate with the KMS public key:

``` bash
openssl x509 -req \
  -in cert.csr \
  -signkey temp_private_key.pem \
  -out certificate.pem \
  -days 730 \
  -force_pubkey kms_public_key.pem
```

Convert the certificate to DER:

``` bash
openssl x509 \
  -in certificate.pem \
  -outform DER \
  -out certificate.cer
```

Calculate the Base64URL-encoded SHA-1 certificate thumbprint:

``` bash
openssl dgst -sha1 -binary certificate.cer \
  | base64 \
  | tr '+/' '-_' \
  | tr -d '='
```

Save the resulting thumbprint securely. Use the exact format required by
the Amazon Quick SharePoint connection form.

Clean up temporary files after confirming that the certificate has been
created:

``` bash
rm -f temp_private_key.pem cert.csr public_key.der kms_public_key.pem certificate.pem
```

Keep `certificate.cer` for uploading to Microsoft Entra ID.

> Follow the current AWS documentation for the exact
> certificate-generation procedure and supported OpenSSL options. Do not
> use the temporary local private key as the application's signing key;
> the intended signing key is the KMS key.

## 4. Create the main Microsoft Entra application

Open the [Microsoft Entra admin center](https://entra.microsoft.com).

Navigate to **Entra ID** → **App registrations** → **New registration**.

Example configuration:

  -----------------------------------------------------------------------
  Setting                             Value
  ----------------------------------- -----------------------------------
  Name                                `QuickSharePointServiceAuth`

  Supported account types             Accounts in this organizational
                                      directory only (single tenant)

  Redirect URI                        Leave blank unless the current AWS
                                      instructions specify otherwise
  -----------------------------------------------------------------------

After registration, record:

-   Application (client) ID
-   Directory (tenant) ID

### 4.1 Add API permissions

Open **API permissions** → **Add a permission**.

For the selected-site access design described here, add the required
**Application permissions** specified by the current AWS SharePoint
connector documentation. The implementation discussed in this guide
used:

**Microsoft Graph**

``` text
Sites.Selected
```

**SharePoint**

``` text
Sites.Selected
```

Do not confuse Application permissions with Delegated permissions.

Select **Grant admin consent** and verify that consent is granted.

> Confirm the exact API permission requirements against the current
> Amazon Quick documentation for your connector version. Do not add
> broader permissions unless AWS explicitly requires them for the
> selected configuration.

### 4.2 Upload the certificate

Navigate to **Certificates & secrets** → **Certificates** → **Upload
certificate**.

Upload:

``` text
certificate.cer
```

The uploaded certificate must contain the public key corresponding to
the KMS key ARN configured in Amazon Quick.

## 5. Create the temporary permission-granter application

The main app uses `Sites.Selected`. This permission does not
automatically give it access to every SharePoint site. An administrator
must grant the application access to each site separately.

Create a second app registration:

``` text
Name: Quick-SharePoint-PermissionGranter
Supported account types: Single tenant
```

Record its Application (client) ID.

### 5.1 Add its Microsoft Graph permission

Add the following **Application permission**:

``` text
Microsoft Graph
  Sites.FullControl.All
```

Grant admin consent.

### 5.2 Create a client secret

Navigate to **Certificates & secrets** → **Client secrets** → **New
client secret**.

Copy the secret **Value** immediately and store it securely. It is used
by the permission-grant script and should never be committed to source
control or pasted into chat.

The temporary application is only used to grant site-level permissions.
Amazon Quick uses the main application, not this temporary application,
to connect to SharePoint.

## 6. Find the SharePoint Site ID

Open the SharePoint site in a browser while signed in. Append:

``` text
/_api/site/id
```

Example:

``` text
https://YOUR_TENANT.sharepoint.com/sites/YOUR_SITE/_api/site/id
```

The response contains XML similar to:

``` xml
<d:Id m:type="Edm.Guid">YOUR-SITE-GUID</d:Id>
```

Copy the GUID.

For the implementation discussed in this project:

``` text
Site URL:
https://ubaidtech025.sharepoint.com/sites/AWSQuickTest

Site ID:
f23b910c-e03c-4de5-8f8f-0b881d7fc51a
```

Replace these example values if you are implementing the guide in
another tenant or site.

## 7. Grant the main application access to the SharePoint site

### 7.1 Set environment variables

Use your own tenant and application IDs:

``` bash
export TENANT_ID="YOUR_TENANT_ID"
export GRANTER_CLIENT_ID="TEMPORARY_APP_CLIENT_ID"
export MAIN_CLIENT_ID="MAIN_APP_CLIENT_ID"
export MAIN_APP_NAME="QuickSharePointServiceAuth"
export SITE_ID="YOUR_SHAREPOINT_SITE_ID"
```

Do not put the temporary app's client secret in an environment variable
that may be saved in shell history. The script below prompts for it
securely.

### 7.2 Create the Python script

Save as `grant_site_permission.py`:

``` python
import os
import json
import getpass
import urllib.parse
import urllib.request
import urllib.error

TENANT_ID = os.environ["TENANT_ID"]
GRANTER_CLIENT_ID = os.environ["GRANTER_CLIENT_ID"]
MAIN_CLIENT_ID = os.environ["MAIN_CLIENT_ID"]
MAIN_APP_NAME = os.environ["MAIN_APP_NAME"]
SITE_ID = os.environ["SITE_ID"]

secret = getpass.getpass("Temporary app client secret: ")

# 1. Obtain a Microsoft Graph access token using the
#    temporary permission-granter application.
token_url = (
    f"https://login.microsoftonline.com/{TENANT_ID}"
    "/oauth2/v2.0/token"
)

token_data = urllib.parse.urlencode({
    "client_id": GRANTER_CLIENT_ID,
    "client_secret": secret,
    "scope": "https://graph.microsoft.com/.default",
    "grant_type": "client_credentials"
}).encode()

try:
    req = urllib.request.Request(
        token_url,
        data=token_data,
        headers={
            "Content-Type": "application/x-www-form-urlencoded"
        }
    )

    with urllib.request.urlopen(req) as response:
        token = json.loads(response.read())["access_token"]

    print("Successfully obtained Microsoft Graph token.")

except Exception as exc:
    print("Authentication failed:", exc)
    raise SystemExit(1)

# 2. Grant the main application access to this specific site.
graph_url = (
    f"https://graph.microsoft.com/v1.0/"
    f"sites/{SITE_ID}/permissions"
)

payload = {
    "roles": ["fullcontrol"],
    "grantedToIdentities": [{
        "application": {
            "id": MAIN_CLIENT_ID,
            "displayName": MAIN_APP_NAME
        }
    }]
}

req = urllib.request.Request(
    graph_url,
    data=json.dumps(payload).encode(),
    headers={
        "Authorization": f"Bearer {token}",
        "Content-Type": "application/json"
    },
    method="POST"
)

try:
    with urllib.request.urlopen(req) as response:
        result = json.loads(response.read())

    print("Permission granted successfully!")
    print(json.dumps(result, indent=2))

except urllib.error.HTTPError as exc:
    print("Permission grant failed.")
    print("HTTP status:", exc.code)
    print(exc.read().decode())
```

Run it:

``` bash
python3 grant_site_permission.py
```

Enter the temporary application's client secret when prompted.

Expected output:

``` text
Successfully obtained Microsoft Graph token.
Permission granted successfully!
```

The script:

1.  Authenticates the temporary app using the client credentials flow.
2.  Requests a Microsoft Graph access token.
3.  Calls the Microsoft Graph site permissions endpoint.
4.  Grants the main app the `fullcontrol` role on the specified
    SharePoint site.

The `fullcontrol` role is scoped to the individual site in this
selected-sites model. It does not mean the main application has
tenant-wide access to every SharePoint site.

## 8. Give Amazon Quick access to the KMS key

In Amazon Quick, navigate to the account permissions area for AWS
resources and AWS Key Management Service.

1.  Enable/configure KMS access as required by the console.
2.  Select or enter the KMS key ARN created earlier.
3.  Save the configuration.

The exact menu labels may vary with the Amazon Quick UI version.

## 9. Create the SharePoint Knowledge Base in Amazon Quick

Navigate to the Knowledge section and start creating a Knowledge Base
using **Microsoft SharePoint Online**.

Choose the administrator-managed service credential option, where
available.

Enter the values for:

  Field                    Value
  ------------------------ ---------------------------------------------
  SharePoint domain        `https://YOUR_TENANT.sharepoint.com`
  Tenant ID                Your Entra tenant ID
  Client ID                Main app's client ID
  KMS key ARN              KMS key in the Amazon Quick AWS account
  Certificate thumbprint   Matching certificate's Base64URL thumbprint

### 9.1 Configure the SharePoint site

For the site input, select:

``` text
Site URLs
```

Enter the site URL, for example:

``` text
https://ubaidtech025.sharepoint.com/sites/AWSQuickTest
```

Do not enter a SharePoint browser view URL such as a
`Forms/AllItems.aspx` URL in the Site URLs field.

If you need to index only a particular folder, use the connector's
specific SharePoint path option rather than treating a folder URL as a
site URL.

### 9.2 ACL configuration

The initial implementation described here used:

``` text
ACL management: Disabled
```

**Security implication:** With ACL management disabled, individual
SharePoint user permissions are not enforced as per-user retrieval
restrictions in the Knowledge Base. Anyone who can query the Knowledge
Base may be able to retrieve indexed content from it.

If document-level access control is required, design and configure ACL
management before creating the Knowledge Base. Verify the current AWS
requirements for the additional Entra permissions and connector
configuration. Do not assume ACL settings can be changed after creation.

### 9.3 Create and sync

Create the Knowledge Base and wait for the initial synchronization to
finish.

Verify:

-   The Knowledge Base is created successfully.
-   The sync completes without errors.
-   Documents are indexed.
-   Test questions retrieve relevant SharePoint content.

## 10. Create a Space and attach the Knowledge Base

Navigate to **Spaces** and create a Space.

Example:

``` text
Name: Clothing-Sales-Space

Description:
Central knowledge space for product information,
pricing, policies and sales documentation.
```

Open the Space and select the option to add knowledge.

Choose **Knowledge bases**, select the SharePoint Knowledge Base, and
save.

The Space now provides a reusable grouping for the business knowledge
used by the agent.

## 11. Create the custom Clothing Sales Agent

Navigate to the Agents area and create a custom agent.

Example agent name:

``` text
Clothing Sales Assistant
```

Example description:

``` text
An assistant for sales employees that answers questions
about clothing products, sizes, colours, pricing and
company policies using approved business knowledge.
```

### 11.1 Agent creation prompt

Use this prompt as a starting point:

``` text
Create a Clothing Sales Assistant for our clothing business.

The agent should help sales employees answer customer
questions about products, sizes, colours, pricing,
availability, product specifications and company policies.

Use Clothing-Sales-Space as the primary knowledge source.

The agent must:
- Search the available business knowledge before answering.
- Provide accurate product information.
- Never invent prices, stock quantities or product details.
- Clearly state when information is unavailable.
- Recommend suitable alternatives when relevant products
  are present in the knowledge base.
- Use a professional and customer-friendly tone.
- Keep responses concise and easy to understand.
```

### 11.2 Agent instructions

Use the following as a starting instruction set:

``` text
# Role
You are a professional Clothing Sales Assistant.

# Primary knowledge source
Use Clothing-Sales-Space as your primary business
knowledge source.

# Responsibilities
1. Answer questions about clothing products.
2. Provide available product details.
3. Explain sizes, colours, fabrics and specifications.
4. Answer questions about pricing and company policies.
5. Help employees identify suitable product alternatives.

# Rules
1. Never invent product details or prices.
2. Do not assume stock availability.
3. Use only information supported by the available
   business knowledge.
4. If information is unavailable, clearly say so.
5. Do not expose confidential internal information.
6. Do not make unsupported promises about delivery
   or product availability.
7. Be professional, clear and concise.

# Response format
Product name:
Description:
Available sizes:
Available colours:
Price:
Additional information:
```

Remove response fields that are not present in the SharePoint data.

### 11.3 Attach the Space

In the agent's knowledge or capabilities configuration, attach:

``` text
Clothing-Sales-Space
```

Save the agent.

The exact UI labels may vary by Amazon Quick release. Confirm that the
Space is attached to the agent before testing.

### 11.4 Test the agent

Try questions such as:

``` text
What products are available in our catalogue?
```

``` text
What sizes are available for Product X?
```

``` text
What is the price of Product X?
```

``` text
Recommend an alternative to Product X.
```

``` text
What is our return policy?
```

Verify that the answers are supported by the indexed SharePoint
documents. If the agent cannot find information, check the Knowledge
Base sync and the Space attachment.

### 11.5 Publish the agent

After testing, publish the agent using the available Publish action.
Review the published version before sharing it with employees.

## 12. Share the agent with users

Sharing an agent does not necessarily share its underlying Spaces and
Knowledge Bases. Grant users access to each required resource.

For normal sales employees who only need to consume the agent, use
Viewer-level access where supported.

  Resource                    Suggested access   Purpose
  --------------------------- ------------------ -----------------------
  Clothing Sales Agent        Viewer             Use the agent
  Clothing-Sales-Space        Viewer             Access the Space
  SharePoint Knowledge Base   Viewer             Query indexed content

Share the agent, Space and Knowledge Base with the intended users or
groups.

Users who only consume the existing Knowledge Base generally do not need
permission to manage the underlying data source connection.

**Important:** Because this implementation has ACL management disabled,
do not treat Knowledge Base Viewer permissions as a replacement for
SharePoint document-level security. Only share the Knowledge Base with
people who are allowed to see all content indexed into it.

## 13. Add another SharePoint site later

You can use the same main Entra application for additional SharePoint
sites.

For every new site:

1.  Obtain the new site's Site ID.
2.  Set `SITE_ID` to the new GUID.
3.  Run `grant_site_permission.py` again.
4.  Add the new site URL as an additional source in the existing
    Knowledge Base, if the current connector edit workflow supports it.
5.  Run a sync and verify the new content.

Example:

``` bash
export SITE_ID="NEW_SHAREPOINT_SITE_GUID"
python3 grant_site_permission.py
```

You do not need a new main Entra app registration or a new KMS key for
each site.

If the temporary permission-granter app has been deleted, create a new
temporary app with the required Microsoft Graph application permission
and admin consent before running the script. Existing site-level grants
are not automatically removed when the temporary app is deleted.

## 14. Troubleshooting

  -----------------------------------------------------------------------
  Symptom                             Checks
  ----------------------------------- -----------------------------------
  Site URL validation error           Select `Site URLs` as the input
                                      type and enter the site root URL

  Entra authentication failure        Verify tenant ID, client ID,
                                      certificate upload and certificate
                                      thumbprint

  KMS access error                    Verify the KMS key is enabled and
                                      Amazon Quick has the required
                                      access

  Permission grant returns 401/403    Verify the temporary app secret,
                                      Graph application permission and
                                      admin consent

  Permission grant returns 404        Verify the Site ID and that the
                                      site exists

  No documents indexed                Verify the main app's API
                                      permissions and site-level grant

  New site does not sync              Grant the main app access to the
                                      new site and verify the new source
                                      URL

  Agent cannot find documents         Check Knowledge Base sync status
                                      and Space attachment

  User cannot access agent            Check sharing on the Agent, Space
                                      and Knowledge Base
  -----------------------------------------------------------------------

## 15. Security and operational checklist

-   [ ] Main app uses the selected-sites permission model where
    appropriate.
-   [ ] Main app certificate matches the KMS public key.
-   [ ] KMS key is enabled and retained.
-   [ ] Certificate expiration is monitored.
-   [ ] Temporary app secret is stored securely.
-   [ ] Temporary app is retained only as long as needed.
-   [ ] Only required SharePoint sites are granted to the main app.
-   [ ] Knowledge Base content is reviewed before user sharing.
-   [ ] Users are granted only the access they need.
-   [ ] ACL management implications are understood.
-   [ ] Agent answers are tested against the source documents.
-   [ ] No secrets, private keys or tokens are committed to GitHub.

## 16. Environment configuration reference

Use placeholders in documentation and source control.

  ------------------------------------------------------------------------------------------
  Setting                             Example / placeholder
  ----------------------------------- ------------------------------------------------------
  Microsoft 365 tenant                `YOUR_TENANT_NAME`

  Tenant ID                           `YOUR_TENANT_ID`

  SharePoint domain                   `https://YOUR_TENANT.sharepoint.com`

  Main Entra app                      `QuickSharePointServiceAuth`

  Main app Client ID                  `YOUR_MAIN_APP_CLIENT_ID`

  Temporary app                       `Quick-SharePoint-PermissionGranter`

  Temporary app Client ID             `YOUR_GRANTER_APP_CLIENT_ID`

  SharePoint site                     `https://YOUR_TENANT.sharepoint.com/sites/YOUR_SITE`

  SharePoint Site ID                  `YOUR_SITE_GUID`

  KMS Key ARN                         `YOUR_KMS_KEY_ARN`

  Certificate thumbprint              `YOUR_BASE64URL_THUMBPRINT`
  ------------------------------------------------------------------------------------------

Do not publish real client secrets, private keys, access tokens or other
credentials.

## 17. Official documentation

-   [Amazon Quick documentation](https://docs.aws.amazon.com/quick/)
-   [Amazon Quick SharePoint Online
    integration](https://docs.aws.amazon.com/quick/latest/userguide/sharepoint-knowledge-base.html)
-   [Microsoft Graph -- Create site
    permission](https://learn.microsoft.com/en-us/graph/api/site-post-permissions?view=graph-rest-1.0)
-   [Microsoft Graph -- Sites.Selected
    overview](https://learn.microsoft.com/en-us/graph/permissions-selected-overview)
-   [AWS KMS GetPublicKey
    API](https://docs.aws.amazon.com/kms/latest/APIReference/API_GetPublicKey.html)

------------------------------------------------------------------------

**Document purpose:** Reusable implementation reference for connecting
SharePoint Online to Amazon Quick and building a custom agent over the
indexed business content.

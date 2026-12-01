# Auth, hosting, networking

Dec 1, 2026 · @Salike Hassan

## Network layout

Say this in the meeting: "Only the dashboard is public. Everything behind it uses private endpoints and managed identity, with one fixed outbound IP for Yardi."

&#91;embedded content: network layout\]

The HTTP Function and processing apps reach data services through private endpoints. App Service reaches the Function through VNet integration.

## Watch in this order

Start with sign-in, then networking from the basics up, then hosting. If time is short, do steps 1, 5 and 6.

| Step | Watch | Part to watch | What you will understand |
| --- | --- | --- | --- |
| 1 | [Illustrated Guide to OAuth and OpenID Connect](https://www.youtube.com/watch?v=t18YB3xDfXI) | All (about 17 min) | How sign-in and tokens work |
| 2 | [Breaking & Securing OAuth 2.0 in Frontends](https://www.youtube.com/watch?v=oGktdQ45bTg) | 03:45–08:57, then 32:24 to the end | Why tokens stay out of the React app |
| 3 | [Master Class v3, Networking: VNet basics](https://www.youtube.com/watch?v=nDtCSQyG_I8&t=41s) | 00:41–14:26 | VNets and subnets |
| 4 | [Same video: external access](https://www.youtube.com/watch?v=nDtCSQyG_I8&t=2173s) | 36:13–46:13 | How traffic leaves Azure |
| 5 | [Same video: Private Link and DNS](https://www.youtube.com/watch?v=nDtCSQyG_I8&t=8780s) | 2:26:20–2:38:47 | Private endpoints |
| 6 | [Same video: private DNS zones](https://www.youtube.com/watch?v=nDtCSQyG_I8&t=9978s) | 2:46:18–2:51:41 | Why names resolve to private IPs |
| 7 | [App Service and VNet Integration Options](https://www.youtube.com/watch?v=5P14Q--Q9vE) | All (2020, older) | Inbound vs outbound for your app |
| 8 | [Key Vault: Private Endpoint + Private DNS](https://www.youtube.com/watch?v=qibBG5-w5GU) | All (optional) | One setup from end to end |
| 9 | [Flex Consumption: how the plans compare](https://www.youtube.com/watch?v=9_9O3ma2sU0) | All | Defending the hosting choice |

The other videos below are extra reference.

## VNet and private endpoints: videos and docs

Start with the latest videos. For a quick pass, use the older DNS video and the Private Link chapters up to 12:12 and 20:47 to 36:10. Check limits against Microsoft Learn.

### Latest videos (2025–2026)

| Video | Creator | Published | Use it for |
| --- | --- | --- | --- |
| [Azure Master Class v3, Part 6: Networking](https://www.youtube.com/watch?v=nDtCSQyG_I8) | John Savill | Feb 2025 (2:52:06) | Newest full networking lesson found; jump to service endpoints, Private Link and DNS chapters |
| [Should I Pick Azure Functions Flex Consumption Plan?](https://www.youtube.com/watch?v=9_9O3ma2sU0) | Microsoft Azure Developers | Feb 2025 | Defending the hosting plan choice |
| [Lock Down Azure Key Vault: Private Endpoint + Private DNS](https://www.youtube.com/watch?v=qibBG5-w5GU) | InsideStacks (smaller channel, quality not assessed) | Oct 2025 | Seeing a private endpoint set up end to end |
| [Azure Weekly Update, 27 November 2026](https://www.youtube.com/watch?v=2omuG1Exp1Q) | John Savill | Nov 2026 (page not opened) | Recent Azure changes, not a networking lesson |

### Older but focused videos (John Savill)

| Video | Published | Use it for |
| --- | --- | --- |
| [Private Endpoint DNS Exploration](https://www.youtube.com/watch?v=rXbamGNz-xQ) | Nov 2021 | Why DNS decides whether a private endpoint works; short |
| [Microsoft Azure Private Link Deep Dive](https://www.youtube.com/watch?v=57ZwdztCx2w) | Nov 2021 | Private endpoints at 4:28, DNS from 20:47 |
| [Azure App Service and Virtual Network Integration Options](https://www.youtube.com/watch?v=5P14Q--Q9vE) | Sep 2020 | Inbound vs outbound options |

Source for John Savill's course links: [the Master Class repo](https://github.com/johnthebrit/AzureMasterClass).

### Microsoft Learn

| Page | Updated | Use it for |
| --- | --- | --- |
| [What is a private endpoint?](https://learn.microsoft.com/azure/private-link/private-endpoint-overview) | Aug 2026 | Basics and limits; public access is not blocked automatically |
| [Private endpoint DNS integration scenarios](https://learn.microsoft.com/azure/private-link/private-endpoint-dns-integration) | Sep 2025 | Private DNS zones, hub-and-spoke, on-premises |
| [Functions networking options](https://learn.microsoft.com/azure/azure-functions/functions-networking-options) | Sep 2026 | Flex subnet: /27 minimum, /26 for multiple apps |
| [Tutorial: isolate App Service back-end traffic](https://learn.microsoft.com/azure/app-service/tutorial-networking-isolate-vnet) | Apr 2026 | Hands-on VNet integration plus private endpoints |
| [NAT Gateway with App Service](https://learn.microsoft.com/en-my/azUre/app-service/overview-nat-gateway-integration) |  | Fixed outbound IP for Yardi |

## Okta authentication: links and videos

The BFF holds the Okta tokens and calls the Function with the user's access token. The Function validates it. Azure resources use managed identity, and the user ID travels only as data.

| Link | Type | Takeaway | Note |
| --- | --- | --- | --- |
| [An Illustrated Guide to OAuth and OpenID Connect](https://www.youtube.com/watch?v=t18YB3xDfXI) | Video, OktaDev | OAuth vs OIDC, ID vs access token | YouTube page not opened; mirror lists 16:36, 2019 |
| [Okta authorization servers](https://developer.okta.com/docs/concepts/auth-servers/) | Okta docs | Why a custom authorization server |  |
| [Breaking & Securing OAuth 2.0 in Frontends](https://www.youtube.com/watch?v=oGktdQ45bTg) | Video, GOTO Conferences | Keeping tokens safe from the React app | Opened; published Mar 11, 2026; about 41 min by chapters |
| [Validate JWTs in .NET](https://developer.okta.com/code/dotnet/jwt-validation/) | Okta docs | Signature, issuer, audience, expiry, scope |  |

## Hosting plan

Keep App Service for the dashboard, run the Functions on Flex Consumption, and move Service Bus to Premium. Put everything in East US, next to the data.

| Component | Host on | Why |
| --- | --- | --- |
| React dashboard + BFF | App Service P1v2 Linux | VNet integration to reach the private API |
| HTTP API | Flex Consumption, own app | Supports an inbound private endpoint ([source](https://learn.microsoft.com/en-US/Azure/azure-functions/functions-networking-options)) |
| Extract, reconcile, recovery, report | Flex Consumption, processing app | Scales with queue load ([source](https://learn.microsoft.com/azure/azure-functions/functions-scale)) |
| Yardi PDF fetch | Flex for plain HTTP or API; Container Apps job for a real browser | Flex does not support containers in its GA offering |
| Messaging | Service Bus Premium | Private endpoints need Premium ([source](https://learn.microsoft.com/azure/service-bus-messaging/secure-service-bus)) |

Premium changes the cost estimate, so raise it in the meeting.

## Questions for the client

- [ ] Is private networking mandatory, or is identity plus IP firewall enough?
- [ ] Is there an existing hub VNet, VPN or central DNS?
- [ ] Does Yardi offer an API, or only browser login? Does it allowlist IPs?
- [ ] Do we have Okta API Access Management?
- [ ] Who creates the Okta authorization server, scopes and groups?
- [ ] Which actions need which role?
- [ ] How long should sessions last, and how fast must access be revoked?

## Check before committing

- Microsoft-hosted pipeline agents can't reach private endpoints. Plan self-hosted agents or Managed DevOps Pools.
- Private connectivity for ACS email is not verified.
- NAT Gateway behaviour for Flex apps still needs checking; the App Service NAT page does not cover Functions.

## My notes

-

### OAuth 2.0 and OIDC notes

OAuth 2.0 answers "what may this app do?" OpenID Connect (OIDC) adds "who signed in?" on top of it. Source: [An Illustrated Guide to OAuth and OpenID Connect](https://www.youtube.com/watch?v=t18YB3xDfXI).

#### The problem it solves

- Apps once asked for your username and password to reach another service. You could not trust how they stored them or what they read.
- With OAuth 2.0 you give an app a limited key instead. This is delegated authorization, and you can revoke it.

#### Example

A joke site wants to invite your friends. You pick your email provider, sign in there and click **Allow**. The site can now read your contacts, and nothing else.

#### Terms

| Term | Meaning | In your design |
| --- | --- | --- |
| Resource owner | The person who owns the data | The dashboard user |
| Client | The app that wants access | The BFF on App Service |
| Authorization server | Signs the user in and issues tokens | Okta custom authorization server |
| Resource server | The API holding the data; it trusts the authorization server | The HTTP Function |
| Redirect URI (callback) | Where the user is sent back after consent | A BFF callback URL |
| Response type | What the client expects back, usually `code` | `code` |
| Scope | A specific permission requested | `openid` plus your API scopes |
| Consent | The user approving those scopes |  |
| Client ID and secret | The client's identity and password, set up in advance | Secret kept in Key Vault |
| Authorization code | Short-lived code swapped for tokens |  |
| Access token | The key sent to the resource server | Sent by the BFF to the Function |

The authorization server and resource server can be the same system or separate ones.

#### Authorization code flow

&#91;embedded content: authorization code flow\]

The highlighted steps go directly between client and authorization server, so the browser never sees the secret or the tokens.

#### What OIDC adds

- OAuth alone does not tell the client who you are. It is a key, while OIDC is more like a badge.
- The flow is the same, but the first request includes the `openid` scope.
- Step 5 returns an **ID token** as well as the access token.
- The ID token is a JWT (JSON Web Token). Its **claims** include who you are, when you signed in and when it expires, and tampering is detectable.
- The client can request more profile details, such as email, using the access token.
- An authorization server that supports OIDC is also called an identity provider. This is what enables single sign-on (SSO).

|  | Access token | ID token |
| --- | --- | --- |
| Answers | What may be done | Who signed in |
| Read by | The resource server | The client |
| In your design | BFF sends it to the Function | Stays in the BFF; never send it to the API |

#### OIDC flow in your design

&#91;embedded content: OIDC sign-in flow\]

Steps 1 to 5 sign the user in; step 8 uses only the access token, which the Function validates. PKCE and the session cookie go beyond the video.

#### Beyond the video: remember for the meeting

- Use PKCE with the code flow.
- The client should treat the access token as opaque. The Function validates signature, issuer, audience, expiry and scope.
- Say it in one line: "The user signs in with Okta using OIDC; the BFF calls our API with an OAuth access token."

### SSO with Okta: how the backend implements it

The BFF signs the user in with Okta and keeps the tokens; the HTTP Function checks every call. Timer and queue Functions have no signed-in user, so they use managed identity only.

#### Sequence diagram

&#91;embedded content: Okta SSO sequence\]

**Sign in (once per session)**

1. The user opens the dashboard in the browser.
2. The BFF finds no session and redirects to Okta.
3. The user signs in. With an active Okta session there is no password prompt; this is SSO.
4. Okta sends an authorization code back to the BFF through the browser.
5. The BFF sends the code, client secret and PKCE verifier directly to Okta.
6. Okta returns the ID and access tokens. The BFF validates the ID token and keeps both server-side.
7. The BFF gives the browser a session cookie.

**Each action (for example, approve invoice)**

8. The browser calls the BFF with the cookie.
9. The BFF calls the HTTP Function with the access token as a Bearer token.
10. The Function gets Okta's signing keys and caches them.
11. It validates the token, then checks scope or group.
12. It writes to SQL and the queue using managed identity, passing the user ID as data.
13. The Function returns the result to the BFF.
14. The BFF returns it and the screen updates.

#### Flow diagram

&#91;embedded content: request check flow\]

#### Build steps

1. In Okta, register a web app with the authorization code flow, PKCE and your callback URL.
2. Set up a custom authorization server with API scopes and a groups claim.
3. In the BFF, add OIDC sign-in with a cookie session (in .NET: `AddOpenIdConnect` and `AddCookie`). Request `offline_access` if you need token refresh.
4. Make the cookie HttpOnly and Secure, and add CSRF protection on state-changing calls.
5. In the HTTP Function, validate the token in middleware: signature, issuer, audience, expiry, then scope or group.
6. Record the Okta user ID in the SQL audit row. Never put a token in a queue message.

## **Service-to-service authentication**

Say this in the meeting: "Between Azure services we use managed identity, so there is no password to store or rotate. Key Vault holds only the secrets we can't avoid, such as third-party credentials."

#### Function App to Azure SQL

| Approach | How it works | When to use |
| --- | --- | --- |
| **Managed identity (recommended)** | Entra token, no password | Both sides are in Azure |
| Service principal | App registration with a secret or certificate | Caller can't use managed identity, for example it runs outside Azure |
| SQL username and password | Connection string, kept in Key Vault | Legacy tools only |

#### Function App to Key Vault

Both options use managed identity.

| Approach | How it works | When to use |
| --- | --- | --- |
| **Key Vault references** | App setting points to the secret; code reads a normal environment variable | Default for configuration secrets |
| Python SDK (`SecretClient`) | Code fetches the secret at runtime | You need control over refresh or dynamic secret names |

#### Setup

1. Turn on a managed identity on the Function App. System-assigned is tied to that app; user-assigned can be shared.
2. In the database, run `CREATE USER [<identity-name>] FROM EXTERNAL PROVIDER;` and grant only the roles needed, such as `db_datareader` and `db_datawriter`.
3. In Python with `mssql-python`, set `Authentication=ActiveDirectoryMSI` in the connection string. For a user-assigned identity, add its client ID as `User Id`.
4. On the vault (RBAC model), assign the **Key Vault Secrets User** role to the identity.
5. Set the app setting to `@Microsoft.KeyVault(VaultName=myvault;SecretName=mysecret)`.

#### Likely questions

- **Does a rotated secret apply immediately?** No. Without a version in the reference it can take up to 24 hours; a configuration change forces a refetch.
- **What if a reference fails?** The app receives the literal reference string, so check this after deployment.
- **Does it work with a private vault?** Yes, if the vault accepts traffic from the app's virtual network. On Flex Consumption that routing is automatic.
- **What about local development?** There is no managed identity on a laptop, so use your own Entra sign-in. In the Python driver, `ActiveDirectoryDefault` is for local development only.

#### Videos and tutorials

| Link | Type | Note |
| --- | --- | --- |
| [Securing Azure Functions with Keys, Key Vaults, Identity, and Networking](https://www.youtube.com/watch?v=Kfy3Hj3VlQw) | Video, Jeff Brown Tech, April 2025 | Best overview; Key Vault part is 07:51 to 13:50 |
| [Azure Function with Managed Identity & SQL](https://www.youtube.com/watch?v=oJ09H89k4RA) | Video, OzApp Builder, February 2025 | SQL connection; probably C#, not Python |
| [Managed Identity Deep Dive](https://www.youtube.com/watch?v=rC1TV0_sIrM) | Video, John Savill, January 2022 | The concept; older |
| [Function app to Azure SQL with managed identity](https://learn.microsoft.com/azure/azure-functions/functions-identity-access-azure-sql-with-managed-identity) | Microsoft Learn tutorial, July 2026 | Setup and permissions; uses SQL bindings, no language-specific code |
| [Passwordless Python to Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/azure-sql-passwordless-migration-python) | Microsoft Learn, February 2026 | The Python side |
| [Key Vault references as app settings](https://learn.microsoft.com/en-in/azure/app-service/app-service-key-vault-references) | Microsoft Learn, April 2026 | Secrets as environment variables |

Video page details were checked, but the videos were not watched.

---
search:
  exclude: true
---

# GetLicenseInfo API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Retrieves the application license information including company details, licensed user counts, subscription dates, and feature flags. This API is restricted to system administrators with the `ViewLicenseInformation` permission.

## Endpoint

```
/api/UIInternals/GetLicenseInfo
```

## Methods

- **GET** `/api/UIInternals/GetLicenseInfo?authenticationTicket=...`
- **POST** `/api/UIInternals/GetLicenseInfo` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser` |

## Response Structure

### Success Response

```xml
<response success="true">
  <LicenseInfo>
    <CompanyName>Acme Corporation</CompanyName>
    <Address>123 Main Street, Suite 100</Address>
    <Country>United States</Country>
    <ContactName>John Smith</ContactName>
    <PhoneNumber>555-0100</PhoneNumber>
    <EmailAddress>admin@acme.com</EmailAddress>
    <IsConcurrent>false</IsConcurrent>
    <UserCount>50</UserCount>
    <ReadonlyUserCount>100</ReadonlyUserCount>
    <ActiveUserCount>135</ActiveUserCount>
    <AuthorUserCount>40</AuthorUserCount>
    <ReaderUserCount>95</ReaderUserCount>
    <DisabledUserCount>5</DisabledUserCount>
    <DatabaseType>SQLServer</DatabaseType>
    <AuthenticationType>INFOROUTER</AuthenticationType>
    <MaxDocumentCount>0</MaxDocumentCount>
    <MaxLibraryCount>0</MaxLibraryCount>
    <AnonymousAccess>true</AnonymousAccess>
    <Workflow>true</Workflow>
    <ComplianceModule>true</ComplianceModule>
    <IRConnect>true</IRConnect>
    <Legacy>false</Legacy>
    <TrialCopy>false</TrialCopy>
    <ExpirationDate>2027-12-31T00:00:00</ExpirationDate>
    <SubscriptionStartDate>2025-01-01T00:00:00</SubscriptionStartDate>
    <SubscriptionEndDate>2027-12-31T00:00:00</SubscriptionEndDate>
  </LicenseInfo>
</response>
```

### Error Response

```xml
<response success="false" error="[ErrorCode] Error message" />
```

## LicenseInfo Properties

| Property | Type | Description |
|----------|------|-------------|
| `CompanyName` | string | Licensed company name |
| `Address` | string | Company address |
| `Country` | string | Company country |
| `ContactName` | string | Primary contact name |
| `PhoneNumber` | string | Contact phone number |
| `EmailAddress` | string | Contact email address |
| `IsConcurrent` | boolean | Whether the license is concurrent (shared seats) or named-user |
| `UserCount` | integer | Number of licensed author (full) seats. |
| `ReadonlyUserCount` | integer | Number of licensed reader (read-only) seats. Readers beyond this take author seats. |
| `ActiveUserCount` | integer | Number of enabled user accounts, `AuthorUserCount` + `ReaderUserCount`, excluding the system administrator. Not a count of signed-in users, and not what the licence is checked against. |
| `AuthorUserCount` | integer | Enabled users who are not read-only. |
| `ReaderUserCount` | integer | Enabled read-only users. |
| `DisabledUserCount` | integer | Number of disabled user accounts |
| `DatabaseType` | string | Licensed database type (e.g., SQLServer, MySQL, Oracle) |
| `AuthenticationType` | string | Authentication type (e.g., INFOROUTER, NATIVE) |
| `MaxDocumentCount` | integer | Maximum number of documents allowed (0 = unlimited) |
| `MaxLibraryCount` | integer | Maximum number of libraries allowed (0 = unlimited) |
| `AnonymousAccess` | boolean | Whether anonymous (guest) access is licensed |
| `Workflow` | boolean | Whether the license carries the workflow features. This is the license's flag alone: unless `Legacy` is true, workflow also stops the day after `SubscriptionEndDate` (no grace period). Whether it is usable now is `WorkflowIsOn` in [ServerInfo](../ServerInfo.md). |
| `ComplianceModule` | boolean | Whether the license carries the Compliance module: its signed `ComplianceModule` option. This is the license's flag alone: unless `Legacy` is true, the module also stops the day after `SubscriptionEndDate` (no grace period). Whether it is usable now is `ComplianceModuleIsOn` in [ServerInfo](../ServerInfo.md). |
| `IRConnect` | boolean | Whether the licence allows infoRouter Connect (AI): its signed `IRConnect` option. This is the licence's flag alone: Connect also stops the day after `SubscriptionEndDate` (no grace period) and needs a configured Connect service. Whether it is usable now is `ConnectIsOn` in [ServerInfo](../ServerInfo.md). |
| `Legacy` | boolean | Whether the license marks the customer as a legacy customer (its `Legacy` node, which sales set per customer). For a legacy customer workflow and the Compliance module do not depend on the support subscription; for any other customer they work only while it is running. |
| `TrialCopy` | boolean | Whether this is a trial license |
| `ExpirationDate` | DateTime | License expiration date (ISO 8601) |
| `SubscriptionStartDate` | DateTime | Subscription start date (ISO 8601) |
| `SubscriptionEndDate` | DateTime | Subscription end date (ISO 8601) |

## Required Permissions

- Administrators only: User must have `ViewLicenseInformation` admin permission
- Non-admin users will receive an insufficient rights error

## Use Cases

1. **License Monitoring**
   - Check remaining user seat capacity
   - Monitor subscription expiration dates
   - Verify licensed features

2. **Administration Dashboard**
   - Display license status on admin control panel
   - Show active vs. licensed user counts
   - Alert on approaching subscription expiration

3. **Compliance Reporting**
   - Document license entitlements
   - Audit user seat usage

## Example Requests

### Request (GET)

```
GET /api/UIInternals/GetLicenseInfo?authenticationTicket=abc123-def456 HTTP/1.1
Host: server.example.com
```

### Request (POST)

```
POST /api/UIInternals/GetLicenseInfo HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=abc123-def456
```

## Integration Examples

### JavaScript/Client-Side

```javascript
async function getLicenseInfo() {
    const ticket = getUserAuthTicket();
    const url = `/api/UIInternals/GetLicenseInfo?authenticationTicket=${encodeURIComponent(ticket)}`;

    const response = await fetch(url);
    const xmlText = await response.text();
    const parser = new DOMParser();
    const xmlDoc = parser.parseFromString(xmlText, "text/xml");

    const root = xmlDoc.querySelector("response");
    if (root.getAttribute("success") === "true") {
        const info = xmlDoc.querySelector("LicenseInfo");
        return {
            companyName: info.querySelector("CompanyName").textContent,
            userCount: parseInt(info.querySelector("UserCount").textContent),
            readerSeats: parseInt(info.querySelector("ReadonlyUserCount").textContent),
            activeUserCount: parseInt(info.querySelector("ActiveUserCount").textContent),
            authorUserCount: parseInt(info.querySelector("AuthorUserCount").textContent),
            readerUserCount: parseInt(info.querySelector("ReaderUserCount").textContent),
            disabledUserCount: parseInt(info.querySelector("DisabledUserCount").textContent),
            isConcurrent: info.querySelector("IsConcurrent").textContent === "true",
            workflow: info.querySelector("Workflow").textContent === "true",
            complianceModule: info.querySelector("ComplianceModule").textContent === "true",
            trialCopy: info.querySelector("TrialCopy").textContent === "true",
            expirationDate: info.querySelector("ExpirationDate").textContent,
            subscriptionEndDate: info.querySelector("SubscriptionEndDate").textContent
        };
    } else {
        const error = root.getAttribute("error");
        throw new Error(error);
    }
}

// Usage example
async function displayLicenseStatus() {
    try {
        const license = await getLicenseInfo();
        // Readers beyond the reader seats take author seats.
        const authorSeatsInUse = license.authorUserCount
            + Math.max(0, license.readerUserCount - license.readerSeats);
        const availableSeats = license.userCount - authorSeatsInUse;

        console.log(`Company: ${license.companyName}`);
        console.log(`Author seats: ${authorSeatsInUse} of ${license.userCount} in use (${availableSeats} available)`);
        if (authorSeatsInUse >= 0.9 * license.userCount) console.warn('90% of the author seats are in use');
        console.log(`Active users: ${license.activeUserCount}`);
        console.log(`Subscription ends: ${license.subscriptionEndDate}`);
        console.log(`Workflow enabled: ${license.workflow}`);
    } catch (error) {
        console.error("Failed to get license info:", error);
    }
}
```

## Notes

- **ActiveUserCount** is the sum of `AuthorUserCount` and `ReaderUserCount`. To check the licence, use
  author seats in use = `AuthorUserCount` + max(0, `ReaderUserCount` − `ReadonlyUserCount`), compared with
  `UserCount`.
- **MaxDocumentCount** and **MaxLibraryCount** of 0 means unlimited.
- **ExpirationDate**, **SubscriptionStartDate**, and **SubscriptionEndDate** are returned in ISO 8601 format.
- Boolean values (`IsConcurrent`, `AnonymousAccess`, `Workflow`, `ComplianceModule`, `IRConnect`, `Legacy`, `TrialCopy`) are returned as lowercase strings ("true"/"false").
- `AnonymousAccess` is also reported by [ServerInfo](../ServerInfo.md), which needs no ticket - use that one when the answer is needed before anybody has signed in. For workflow and the Compliance module ServerInfo reports whether they can be used today (`WorkflowIsOn`, `ComplianceModuleIsOn`), not only whether the license carries them.
- License data is read from a `license.lic` file in the application configuration path.

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is expired or unknown |
| `4030` | the caller may not view server status - including a caller with no ticket |


Common error responses:

| Error | Description |
|-------|-------------|
| `[901]Session expired or Invalid ticket` | Invalid or expired authentication ticket |
| `[921]Insufficient rights` | User does not have `ViewLicenseInformation` admin permission |

## Related APIs

- `UpdateApplicationLicense` - Update the application license
- `ServerInfo` - Get basic server information (no authentication required)
- `getApplicationParameters` - Get application parameters (role-based response)
- `AuthenticateUser` - Authenticate and obtain a ticket

## Version History

- **New in current version**: Provides programmatic access to license details for administration dashboards
- Admin-only for security reasons

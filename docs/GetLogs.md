# GetLogs API

**Available in:** infoRouter 8.7 and 9.x

Returns the server log entries for a specified log type and date.

## Endpoint

```
/srv.asmx/GetLogs
```

## Methods

- **GET** `/srv.asmx/GetLogs?authenticationTicket=...&logType=...&logDate=...`
- **POST** `/srv.asmx/GetLogs` (form data)
- **SOAP** Action: `http://tempuri.org/GetLogs`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser` |
| `logType` | string | Yes | The type of log to retrieve (see valid values below) |
| `logDate` | string | Yes | The date of the log in `yyyy-MM-dd` format (e.g., `2021-05-27`) |

## Valid logType Values

| Value | Description |
|-------|-------------|
| `Errors` | Application error logs |
| `LoginAttempts` | Failed login attempt logs |
| `Logins` | Successful login logs |
| `Notifications` | Email notification logs |
| `Information` | Informational entries |
| `Warning` | Warnings |
| `Upgrade` | What an upgrade did |
| `Maintenance` | What the daily maintenance jobs did |
| `IRConnect` | One record per infoRouter Connect call — see below |
| `Alerts` | What happened to the server alerts: raised, severity changed, dismissed (by whom), cleared — see GetServerAlerts |
| `Telegram` | infoRouter for Telegram: a Telegram account linked to a user, or the link removed, with who did it |

> **New in 9.2.** `Information`, `Warning`, `Upgrade` and `Maintenance` have always been written by
> the server but could not be read back through this API until 9.2. `IRConnect` is new.

### The `IRConnect` log

One record per call to the infoRouter Connect AI service, written when the call finishes — success
or failure — and **only when the instance has switched it on**. It is off by default, so an
instance that has not configured `IRConnect.CallLogging` will find no records here at all.

Each record carries which document, which operation, how long the call waited and took, what it
returned in sizes and counts, and the token counts it was charged for. At the `Full` level it also
carries the text sent and the content returned, which means document content on disk; see the
`IRConnect.CallLogging` setting.

### Turning the `IRConnect` log on

It is off by default and is set with `IRConnect.CallLogging` in the application settings, to one of
three levels:

| Level | What each record holds |
|-------|------------------------|
| `Off` | Nothing is logged. The default. |
| `Simple` | Everything about a call except what the document says: which document and version, its path, the options the call was made with, how long it waited and how long it took, the size or count of each thing that came back, and the tokens it was charged. |
| `Full` | `Simple`, plus the text sent to Connect and the content it returned. |

> **`Full` writes document text to disk in clear**, into these daily log files, where the ordinary
> log retention and the ordinary backup will pick it up. It is for working out why a model answered
> the way it did — a developer's machine, or a customer's for a bounded period and with their
> agreement. It should not be the resting state of a production instance.

`IRConnect.KeepCallLogsFor` is how many days of these are kept; the daily maintenance deletes the
rest. It defaults to 30 and is separate from `KeepErrorLogsFor`, because this log is written once
per call rather than once per failure and fills far faster.

## Response

### Success Response

The response XML varies depending on the `logType` requested. The log entries are wrapped inside a `<Value>` element.

#### Errors

```xml
<root success="true">
  <Value>
    <Error>
      <LogDate>2025-01-15T10:30:00Z</LogDate>
      <ExceptionNumber>-2146233088</ExceptionNumber>
      <Message>Error description</Message>
      <Source>ErrorSource</Source>
      <StackTrace>Stack trace details...</StackTrace>
      <Platform>
        <AppVersion>8.7.100</AppVersion>
        <DbType>SqlServer</DbType>
        <OS>Win32NT</OS>
        <OSVersion>10.0.26200</OSVersion>
        <Language>English (United States)</Language>
      </Platform>
    </Error>
    <!-- Additional Error entries -->
  </Value>
</root>
```

#### Logins

```xml
<root success="true">
  <Value>
    <Login>
      <LogDate>2025-01-15T09:00:00Z</LogDate>
      <UserName>jsmith</UserName>
      <UserId>42</UserId>
      <FirstName>John</FirstName>
      <LastName>Smith</LastName>
      <Email>jsmith@example.com</Email>
      <IpAddress>192.168.1.100</IpAddress>
      <Browser>Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/131.0</Browser>
    </Login>
    <Login>
      <LogDate>2025-01-15T09:02:00Z</LogDate>
      <UserName>mjones</UserName>
      <UserId>57</UserId>
      <FirstName>Mary</FirstName>
      <LastName>Jones</LastName>
      <Email>mjones@example.com</Email>
      <IpAddress>192.168.1.101</IpAddress>
      <Browser>Mozilla/5.0 (Macintosh; Intel Mac OS X 14_5) Safari/605.1</Browser>
      <SignInMethod>Microsoft</SignInMethod>
      <ProviderEmail>mary.jones@example.com</ProviderEmail>
      <Match>Linked</Match>
    </Login>
    <!-- Additional Login entries -->
  </Value>
</root>
```

#### LoginAttempts

```xml
<root success="true">
  <Value>
    <LoginAttempt>
      <LogDate>2025-01-15T09:05:00Z</LogDate>
      <UserName>unknownuser</UserName>
      <IpAddress>192.168.1.100</IpAddress>
      <HostName>workstation1</HostName>
      <Platform>Windows</Platform>
      <Browser>Chrome</Browser>
    </LoginAttempt>
    <LoginAttempt>
      <LogDate>2025-01-15T09:06:00Z</LogDate>
      <UserName>someone@example.com</UserName>
      <IpAddress>192.168.1.102</IpAddress>
      <HostName>192.168.1.102</HostName>
      <Platform></Platform>
      <Browser></Browser>
      <SignInMethod>Google</SignInMethod>
      <ProviderEmail>someone@example.com</ProviderEmail>
      <ErrorCode>4015</ErrorCode>
    </LoginAttempt>
    <!-- Additional LoginAttempt entries -->
  </Value>
</root>
```

#### Where a sign-in came from

`IpAddress` is the caller's address as the server's connection sees it. Behind a reverse proxy (IIS ARR, a load
balancer) that is the proxy's address: `X-Forwarded-For` is not read. `Browser` is the caller's User-Agent; a
`Login` record carries it since 9.0.321, and records written before 9.0.321 have neither `IpAddress` nor `Browser`.
In a `LoginAttempt`, `HostName` repeats the address (no reverse lookup is made) and `Platform` is empty.

#### Sign-ins an identity provider vouched for

Since 9.0.321 a `Login` or `LoginAttempt` record of a sign-in with Microsoft, Google
([AuthenticateWithMicrosoft](AuthenticateWithMicrosoft.md), [AuthenticateWithGoogle](AuthenticateWithGoogle.md), [RenewTicket1](RenewTicket1.md)'s `ReauthToken`)
or the OpenID Connect sign-in page carries more. A password sign-in's record is as it was.

| Element | Description |
|---------|-------------|
| `SignInMethod` | `Microsoft`, `Google` or `OpenIdConnect` |
| `ProviderEmail` | The address the provider gave. Empty for a token refused before it was believed (not verified, the provider switched off or out of reach) |
| `Match` | How the user was found: `Linked` (the account is linked to the user), `Address` (the one user with the address; linked now), `Chosen` (picked from several with the address; linked now). Left out when nobody was found |
| `ErrorCode` | `LoginAttempt` only: the refusal's reason. It is the answer's `errorCode`, except for a refusal by the state of the account (disabled `4000`, licence), which the answer reports as `4010`, as `AuthenticateUser` does; the log keeps the reason |

`UserName` is the user found, or, when nobody was, the address given (or the name chosen); empty for a refused token,
or the session's user for a `RenewTicket`.

#### Notifications

```xml
<root success="true">
  <Value>
    <Notification>
      <LogDate>2025-01-15T11:00:00Z</LogDate>
      <UserId>42</UserId>
      <UserName>jsmith</UserName>
      <email>jsmith@example.com</email>
      <Path>/MyLibrary/Documents/report.pdf</Path>
      <EventType>DocumentCreated</EventType>
      <DeliveryType>Email</DeliveryType>
      <Problem></Problem>
    </Notification>
    <!-- Additional Notification entries -->
  </Value>
</root>
```

#### IRConnect

One `<ConnectCall>` per call made to the infoRouter Connect AI service, written when the call
finished. `<ReturnedContent>` holds one element per thing the call produced, with its `length` —
characters for text, a count for a list. At the `Simple` level those elements are empty; at `Full`
each holds what came back.

Only an administrator reads that content (since 9.0.322). For an Audit Manager every `SentText` and
every element under `<ReturnedContent>` that holds something comes back empty, marked
`withheld="true"`, with its `length` kept: the content is from documents the reader may have no right
to read. Everything else about the call is the same for both.

```xml
<root success="true">
  <Value>
    <ConnectCall>
      <LogDate>2026-08-14T10:55:12.870Z</LogDate>
      <Server>YODA</Server>
      <Operation>profile</Operation>
      <DocumentId>1491</DocumentId>
      <VersionNumber>1000000</VersionNumber>
      <Path>/Public/Configuring-InfoRouter-Content-Search.pdf</Path>
      <RequestedBy>System Administrator</RequestedBy>
      <Priority>UserRequested</Priority>
      <Options ScrubPii="true" ProviderId="" MaxTags="10" SentAs="file" />
      <Timing QueuedSeconds="3.56" ElapsedSeconds="8.91" />
      <Status>Success</Status>
      <Model>claude-sonnet-4-5</Model>
      <Provider>anthropic</Provider>
      <Usage PromptTokens="1638" CompletionTokens="300" ProviderCalls="1" />
      <ReturnedContent>
        <Summary length="655" />
        <Description length="141" />
        <Abstract length="286" />
        <Tags length="10" />
        <Types length="0" version="393781196" />
        <ExtractedFields length="0" />
      </ReturnedContent>
    </ConnectCall>
    <!-- Additional ConnectCall entries -->
  </Value>
</root>
```

| Element | Description |
|---------|-------------|
| `Operation` | `summarize`, `keywords`, `ocr`, `profile`, or `status` / `document-types` for the two calls that keep the document type list in step |
| `Path` | The document's full path, in the form the APIs take |
| `RequestedBy` / `Priority` | Who the work was queued for, and whether anyone was waiting: `UserRequested` or `Automatic` |
| `Timing` | Seconds the job waited in the queue, and seconds the call itself took |
| `Status` | `Success`, `NoText` (Connect read the document and found nothing to work with) or `Failed`, which adds an `<Error>` element |
| `Model` / `Provider` | The AI model and provider that answered. On an `analyze` call that only filled in a named property set, the model of that extraction (since 9.0.322; it was empty before). Empty when no model was called |
| `Usage` | The tokens the call was charged, and `ProviderCalls`: how many AI model calls Connect made for it (since 9.0.322). `ProviderCalls="0"` is a request that needed none, such as markdown, redacted text or OCR text only, which is why it has no model. Tokens are absent on `ocr`, `status` and `document-types`, which call no model, and on an extraction-only call, whose tokens Connect does not report |
| `ReturnedContent` | One element per thing produced; absent entirely for a call that produced nothing |
| `SentText` | At `Full` only: the text Connect was given, or a note that the document file itself was uploaded. Empty and `withheld="true"` for an Audit Manager |

A document with no matching type reads as `<Types length="0" />`. The `version` attribute is the
document type list version the match was made against.

### Error Response

```xml
<root success="false" error="[ErrorCode] Error message" />
```

## Required Permissions

The caller must be an **administrator** or a member of **[Audit Managers]**, who also see the server status, the warehouse status and the licence. Up to 8.7 only administrators could read the logs. In the `IRConnect` log an Audit Manager does not see the document content a `Full` level call log holds (see above).

## Example

### Request (GET)

```
GET /srv.asmx/GetLogs?authenticationTicket=abc123-def456&logType=Errors&logDate=2025-01-15 HTTP/1.1
```

### Request (POST)

```
POST /srv.asmx/GetLogs HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=abc123-def456&logType=Logins&logDate=2025-01-15
```

### Request (SOAP 1.1)

```xml
POST /srv.asmx HTTP/1.1
Content-Type: text/xml; charset=utf-8
SOAPAction: "http://tempuri.org/GetLogs"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <GetLogs xmlns="http://tempuri.org/">
      <authenticationTicket>abc123-def456</authenticationTicket>
      <logType>Errors</logType>
      <logDate>2025-01-15</logDate>
    </GetLogs>
  </soap:Body>
</soap:Envelope>
```

## JavaScript

Every call answers XML with HTTP 200, success or not, so `success` is the thing to branch on and
`errorCode` is the number to report.

```javascript
async function call(action, params) {
  const response = await fetch(`/srv.asmx/${action}?${new URLSearchParams(params)}`);
  const root = new DOMParser()
    .parseFromString(await response.text(), 'text/xml')
    .documentElement;

  if (root.getAttribute('success') !== 'true') {
    throw new Error(`${root.getAttribute('errorCode')}: ${root.getAttribute('error')}`);
  }
  return root;
}
```

One day's entries, under `<Value>`. The date is `yyyy-MM-dd`.

The log types it accepts are `Errors`, `LoginAttempts`, `Logins`, `Notifications`, `Information`,
`Warning`, `Upgrade`, `Maintenance`, `IRConnect`, `Alerts` and `Telegram`. Anything else is answered `4000` with that list
in the message.

```javascript
const root = await call('GetLogs', {
  authenticationTicket: ticket, logType: 'Errors', logDate: '2026-09-16'
});

for (const entry of root.querySelectorAll('Value > Error')) {
  console.log(entry.querySelector('LogDate').textContent, entry.querySelector('Message').textContent);
}
```

A day with nothing in it is a success with an empty result, not an error.

## Notes

- The `logType` parameter is case-insensitive
- If no log file exists for the specified date, an empty `<Value>` element is returned
- Log dates correspond to files stored on disk; use `GetLogStatistics` to discover which dates have log entries and how many entries each date contains
- The `logDate` parameter must be parseable as a date; invalid formats will return an error

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is expired or unknown |
| `4030` | the caller is neither an administrator nor an Audit Manager - including a caller with no ticket |
| `4000` | a log type it does not recognise - the message lists the ones it does |


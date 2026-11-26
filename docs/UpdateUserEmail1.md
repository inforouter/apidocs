# UpdateUserEmail1 API

**Available in:** infoRouter 9.0 and later

Updates the e-mail address of a user. **Your own e-mail address takes your current password**, checked like a sign-in; another user is updated by right, as before.

## Endpoint

```
/srv.asmx/UpdateUserEmail1
```

## Methods

- **GET** `/srv.asmx/UpdateUserEmail1?AuthenticationTicket=...&UserName=...&CurrentPassword=...&NewEmailAddress=...`
- **POST** `/srv.asmx/UpdateUserEmail1` (form data)
- **SOAP** Action: `http://tempuri.org/UpdateUserEmail1`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `AuthenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser` |
| `UserName` | string | Yes | The login name of the user whose e-mail address is updated |
| `CurrentPassword` | string | When `UserName` is you | Your current password. Ignored when `UserName` is another user, and when you do not sign in with an infoRouter password. |
| `NewEmailAddress` | string | Yes | The new e-mail address |

## Response

### Success Response

```xml
<root success="true" />
```

### Error Response

```xml
<root success="false" error="[ErrorCode] Error message" errorCode="4030" />
```

## Required Permissions

- **Your own account:** any signed-in user, with their current password when the e-mail address changes.
- **Another user:** the User Manager role, or managing a library the user belongs to. No password is asked.
- **An administrator's account** (the `sysadmin` account or a member of `[Administrators]`) is changed by administrators only, and the account of a user who holds an administrative role by administrators or by users who hold the same roles; anyone else is refused with `4030`. See [Who may change an administrator's account](rules/administrator-account.md).

## When the current password is asked for

| Who signs in how | Changing your own e-mail address |
|---|---|
| With an infoRouter password | The current password is required and checked. |
| Through an external authority (LDAP, Active Directory, OpenID Connect) | Not asked: there is no infoRouter password, and none that could be reset by e-mail. |
| With Windows authentication on | Not asked: there is no infoRouter password to confirm. |

The password is asked for only when the address really changes. Sending the address the account already has (letter case aside) changes nothing and needs no password.

## Example

### Request (POST)

```
POST /srv.asmx/UpdateUserEmail1 HTTP/1.1
Content-Type: application/x-www-form-urlencoded

AuthenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301&UserName=jdoe&CurrentPassword=MyPassw0rd&NewEmailAddress=jdoe%40example.com
```

### Request (SOAP 1.1)

```xml
POST /srv.asmx HTTP/1.1
Content-Type: text/xml; charset=utf-8
SOAPAction: "http://tempuri.org/UpdateUserEmail1"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <UpdateUserEmail1 xmlns="http://tempuri.org/">
      <AuthenticationTicket>3f2504e0-4f89-11d3-9a0c-0305e82c3301</AuthenticationTicket>
      <UserName>jdoe</UserName>
      <CurrentPassword>MyPassw0rd</CurrentPassword>
      <NewEmailAddress>jdoe@example.com</NewEmailAddress>
    </UpdateUserEmail1>
  </soap:Body>
</soap:Envelope>
```

## Notes

- **The current password is checked like a sign-in:** a wrong one is written to the login log as a failed sign-in, is slowed like one, and counts towards the wrong passwords of the account. The answer is `4030`, not the sign-in's `4010`: the ticket is still good.
- **A notice goes to the old address:** when you change your own e-mail address, infoRouter sends a message to the address it was changed from, naming the account, both addresses and the time. Nothing is sent when the account had no address, or when somebody else updates the account.
- **Why:** the password reset mail goes to the account's e-mail address. A change of that address is therefore confirmed with the password, like a change of the password itself ([ChangeUserPassword1](ChangeUserPassword1.md)).
- **Send the password by POST or SOAP**, over HTTPS; a GET puts it in the address.
- Maximum 64 characters for the e-mail address; a longer value is refused with `4000`.

## Error Codes

| `errorCode` | When |
|---:|---|
| `4030` | The current password is wrong or missing while you change your own e-mail address; or you may not update this user |
| `4000` | The e-mail address is longer than 64 characters, or the mobile number longer than 20 |

A call without a valid ticket, or naming a user that does not exist, is refused as well.

## Related APIs

- [ChangeUserPassword1](ChangeUserPassword1.md) - Change your own password with the current one, or another user's
- [GetUser](GetUser.md) - Read a user's e-mail address and mobile number
- [UpdateUserPreferences](UpdateUserPreferences.md) - Update a user's preferences

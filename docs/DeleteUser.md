# DeleteUser API

**Available in:** infoRouter 8.7 and 9.x

Deletes the specified infoRouter user account. If the system is configured to require password confirmation for user deletion, the caller must have presented their password recently with `RenewTicket`; `DeleteUser1`, which takes the password itself, is the alternative.

## Endpoint

```
/srv.asmx/DeleteUser
```

## Methods

- **GET** `/srv.asmx/DeleteUser?authenticationTicket=...&UserName=...`
- **POST** `/srv.asmx/DeleteUser` (form data)
- **SOAP** Action: `http://tempuri.org/DeleteUser`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |
| `UserName` | string | Yes | The username to delete, or a short ID reference in the format `ID:userid` (e.g., `ID:123`). |

---

## Response

### Success Response

```xml
<response success="true" error="" />
```

### Error Response

```xml
<response success="false" error="[ErrorCode] Error message" />
```

---

## Required Permissions

**An administrator's account** (the `sysadmin` account or a member of `[Administrators]`) can be changed by administrators only; anyone else is refused with `4030`. See [AdministrativeRoles](AdministrativeRoles.md).

**System administrator.** Only system administrators can delete user accounts.

---

## Example

### GET Request (by username)

```
GET /srv.asmx/DeleteUser
  ?authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301
  &UserName=jdoe
HTTP/1.1
```

### GET Request (by user ID)

```
GET /srv.asmx/DeleteUser
  ?authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301
  &UserName=ID:123
HTTP/1.1
```

### POST Request

```
POST /srv.asmx/DeleteUser HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301
&UserName=jdoe
```

### SOAP Request

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
               xmlns:tns="http://tempuri.org/">
  <soap:Body>
    <tns:DeleteUser>
      <tns:AuthenticationTicket>3f2504e0-4f89-11d3-9a0c-0305e82c3301</tns:AuthenticationTicket>
      <tns:UserName>jdoe</tns:UserName>
    </tns:DeleteUser>
  </soap:Body>
</soap:Envelope>
```

---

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

Deletes a user.

```javascript
await call('DeleteUser', { authenticationTicket: ticket, UserName: 'jsmith' });
```

What the user owned does not go with them. Move it first with the `TransferUser...` family -
TransferUserDocumentOwnerships and its neighbours - or it is
left pointing at an account that is gone.

## Notes

- When the password re-prompt policy is on for this action (`PasswordRePromptActions.UserDelete`), the call is refused with error code `4031` unless the caller presented their password recently with `RenewTicket`. See [Actions that ask for the password again](rules/password-re-prompt.md).
- The `UserName` parameter accepts either a plain username string (e.g., `jdoe`) or a short ID reference in the format `ID:userid` (e.g., `ID:123`).
- Deleting a user is permanent and cannot be undone.
- The user's Recycle Bin is emptied into the system recycle bin first, as `EmptyRecycleBin` would do it: nothing in it is purged, and an administrator can still restore or purge the items there.
- Before deleting a user, consider using the `TransferUser*` APIs to transfer the user's data (documents, tasks, subscriptions) to another user.

---

## Related APIs

- [DeleteUser1](DeleteUser1.md) - Delete a user with administrator password confirmation
- [UserExists](UserExists.md) - Check if a user exists before attempting deletion
- TransferUserDocumentOwnerships - Transfer document ownerships before deletion
- TransferUserTasks - Transfer workflow tasks before deletion
- [ChangeUserStatus](ChangeUserStatus.md) - Disable a user account without deleting it

---

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4031` | the password re-prompt policy is on for this action (`UserDelete`) and the caller has not presented their password recently enough: call `RenewTicket` with the password, then repeat. See [Actions that ask for the password again](rules/password-re-prompt.md) |
| `4030` | there is no ticket at all, or the caller is not allowed to delete users |
| `4000` | no user by that name - including a user already deleted, so a second delete is refused rather than accepted |
| `HTTP 400` | a required string parameter was empty; refused by model binding, so there is no error document |

---

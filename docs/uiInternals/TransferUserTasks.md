---
search:
  exclude: true
---

# TransferUserTasks API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Transfers the open workflow tasks of one user to another: all of them, or with `domainName` only those on documents in one library. Used when a user is leaving or is temporarily unavailable.

> **A transfer to the same user is accepted... no longer.** `fromUserName` and `toUserName` may
> not name one account: the call is refused with `4000`, because moving everything away from an
> account and handing it to nobody is not a transfer. It used to be accepted and reported as a
> success.

## Endpoint

```
/api/UIInternals/TransferUserTasks
```

## Methods

- **GET** `/api/UIInternals/TransferUserTasks?authenticationTicket=...&fromUserName=...&toUserName=...&domainName=...`
- **POST** `/api/UIInternals/TransferUserTasks` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |
| `fromUserName` | string | Yes | The username whose tasks will be transferred away. |
| `toUserName` | string | Yes | The username who will receive the transferred tasks. It cannot be a disabled user. |
| `domainName` | string | No | New in 9.0.321. Only the open tasks on documents in this library move; the tasks in other libraries stay. Omitted or empty: every task moves, as before. A name that is no library is refused with `4041`. |

---

## Response

### Success Response

```xml
<root success="true" errorCode="0" movedCount="3" notMovedCount="0" />
```

`movedCount` is how many open tasks moved, `notMovedCount` how many stayed with `fromUserName` because `toUserName` already had the same task (new in 9.0.321).

### Success Response (with warnings)

```xml
<root success="true" errorCode="0" movedCount="2" notMovedCount="1" warnings="Some tasks could not be transferred. 1" />
```

### Error Response

```xml
<root success="false" error="[ErrorCode] Error message" />
```

---

## Required Permissions

**An administrator's work** (the `sysadmin` account or a member of `[Administrators]` as `fromUserName`) can be transferred by administrators only; anyone else is refused with `4030`. Transferring work *to* an administrator is not restricted. See [AdministrativeRoles](../AdministrativeRoles.md).

**Administrators and User Managers**, for any user. **Without `domainName`**, a library manager may also transfer the tasks of the local users of their library, to another of them.

**With `domainName`**, the managers of that library may transfer any user's tasks in it, besides administrators and User Managers; a library manager calling without `domainName`, or for another library, is refused with `4030`. The caller must be able to see both users (a library manager: users who share a library with them), so the receiver is in practice a member of the library.

---

## Example

### GET Request

```
GET /api/UIInternals/TransferUserTasks
  ?authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301
  &fromUserName=jdoe
  &toUserName=jsmith
HTTP/1.1
```

### POST Request

```
POST /api/UIInternals/TransferUserTasks HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301
&fromUserName=jdoe
&toUserName=jsmith
```

## JavaScript

Every call answers XML with HTTP 200, success or not, so `success` is the thing to branch on and
`errorCode` is the number to report.

```javascript
async function call(action, params) {
  const response = await fetch(`/api/UIInternals/${action}?${new URLSearchParams(params)}`);
  const root = new DOMParser()
    .parseFromString(await response.text(), 'text/xml')
    .documentElement;

  if (root.getAttribute('success') !== 'true') {
    throw new Error(`${root.getAttribute('errorCode')}: ${root.getAttribute('error')}`);
  }
  return root;
}
```

Moves the workflow tasks queued against one user to another user.

```javascript
const root = await call('TransferUserTasks', {
  authenticationTicket: ticket,
  fromUserName: 'jsmith',
  toUserName: 'agarcia',
});

// There is no errorCode here - branch on success, and read the optional warnings attribute.
const warnings = root.getAttribute('warnings');
```

An answer may carry a `warnings` attribute when some of the tasks could not be moved - a conflict at
the destination, most often - or when the tasks left a member of `[R&D Managers]` for a user who is not
one ("The designated task assignee is not a member of the retention & disposition managers system
group."): a Dispose or Transfer task can only be completed by a member of that group, so it will have
to move again. It is absent when everything moved and nothing is lost.

This is one of the calls to make before [DeleteUser](../DeleteUser.md): what the account holds does
not go with it.

## Notes

- Transfers the **open** (not yet completed) workflow tasks assigned to `fromUserName`: all of them, or with `domainName` those on documents in that library, stand-alone tasks included.
- If some tasks cannot be transferred (e.g., due to workflow rules), a `warnings` attribute is included in the success response describing the issue.
- When `fromUserName` is a member of `[R&D Managers]` and `toUserName` is not, the tasks still move and the `warnings` attribute says that the new assignee is not in the group; the disposition tasks among them cannot be completed until they are given to a member.
- The response root element is `<root>`, not `<response>`.
- Typically used as part of a user offboarding process. Run all relevant `TransferUser*` APIs before deleting a user.

---

## Related APIs

- [TransferUserDomainMemberships](TransferUserDomainMemberships.md) - Transfer domain memberships
- [TransferUserDocumentOwnerships](TransferUserDocumentOwnerships.md) - Transfer document ownerships
- [TransferUserWorkflowDefinitions](TransferUserWorkflowDefinitions.md) - Transfer workflow definition roles
- [DeleteUser](../DeleteUser.md) - Delete a user after transferring their data

---

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is expired or unknown |
| `4030` | there is no ticket at all |
| `4030` | the caller may not transfer these users' tasks (with `domainName`: is not a manager of that library, an administrator or a User Manager) |
| `4041` | no user by either name, or `domainName` names no library |
| `4000` | `fromUserName` and `toUserName` name the same account |
| `HTTP 400` | `fromUserName` or `toUserName` was empty; refused by model binding, so there is no error document |

Every answer carries an `errorCode` now, including a `0` on success. The family used to write
none at all, so `success` was the only thing a client could branch on.

---

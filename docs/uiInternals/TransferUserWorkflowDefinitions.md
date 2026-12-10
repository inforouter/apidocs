---
search:
  exclude: true
---

# TransferUserWorkflowDefinitions API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Transfers workflow definition roles (assignees and supervisors) from one user to another. The target user replaces the source user in all workflow definitions where the source user is assigned as an assignee or supervisor.

> **A transfer to the same user is accepted... no longer.** `fromUserName` and `toUserName` may
> not name one account: the call is refused with `4000`, because moving everything away from an
> account and handing it to nobody is not a transfer. It used to be accepted and reported as a
> success.

## Endpoint

```
/api/UIInternals/TransferUserWorkflowDefinitions
```

## Methods

- **GET** `/api/UIInternals/TransferUserWorkflowDefinitions?authenticationTicket=...&fromUserName=...&toUserName=...`
- **POST** `/api/UIInternals/TransferUserWorkflowDefinitions` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |
| `fromUserName` | string | Yes | The username whose workflow definition roles will be transferred. |
| `toUserName` | string | Yes | The username who will take over the workflow definition roles. It cannot be a disabled user. |

---

## Response

### Success Response

```xml
<root success="true" />
```

### Success Response (with warnings)

```xml
<root success="true" warnings="Some workflow roles could not be transferred." />
```

### Error Response

```xml
<root success="false" error="[ErrorCode] Error message" />
```

---

## Required Permissions

**Administrators only:** the `sysadmin` account and members of `[Administrators]`, for any user, to anyone, themselves included. Anyone else, User Managers and library managers included, is refused with `4030` ("Access denied. Only administrators can transfer a user's work to another user.") before anything moves. Until 9.0.322 User Managers, and library managers for the local users of their library, could transfer too, and so hand another user's work and access to themselves. See [AdministrativeRoles](../AdministrativeRoles.md).

---

## Example

### GET Request

```
GET /api/UIInternals/TransferUserWorkflowDefinitions
  ?authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301
  &fromUserName=jdoe
  &toUserName=jsmith
HTTP/1.1
```

### POST Request

```
POST /api/UIInternals/TransferUserWorkflowDefinitions HTTP/1.1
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

Moves the workflow definitions one user supervises to another user.

```javascript
const root = await call('TransferUserWorkflowDefinitions', {
  authenticationTicket: ticket,
  fromUserName: 'jsmith',
  toUserName: 'agarcia',
});

// There is no errorCode here - branch on success, and read the optional warnings attribute.
const warnings = root.getAttribute('warnings');
```

An answer may carry a `warnings` attribute when some of the workflow definitions could not be moved - a conflict at
the destination, most often. It is absent when everything moved.

This is one of the calls to make before [DeleteUser](../DeleteUser.md): what the account holds does
not go with it.

## Notes

- Transfers the source user's roles in workflow **definitions** (templates), not active workflow instances (tasks). To transfer active tasks, use `TransferUserTasks`.
- The response root element is `<root>`, not `<response>`.
- Typically used as part of a user offboarding process before deleting the source user.

---

## Related APIs

- [TransferUserTasks](TransferUserTasks.md) - Transfer active workflow tasks
- [TransferUserISOTasks](TransferUserISOTasks.md) - Transfer ISO review tasks
- [DeleteUser](../DeleteUser.md) - Delete a user after transferring their data

---

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is expired or unknown |
| `4030` | there is no ticket at all, or the caller is not an administrator |
| `4041` | no user by either name |
| `4000` | `fromUserName` and `toUserName` name the same account |
| `HTTP 400` | `fromUserName` or `toUserName` was empty; refused by model binding, so there is no error document |

Every answer carries an `errorCode` now, including a `0` on success. The family used to write
none at all, so `success` was the only thing a client could branch on.

---

# GetAllUsers3 API

**Available in:** infoRouter 9.0 and later

Returns a list of users with paging, filtering and sorting, and three parameters more than [GetAllUsers2](GetAllUsers2.md): `onlyUsersInNoLibrary`, to list the users who belong to no library, `lastLogonBefore`, to list the accounts nobody has used since a date, and `userScopeFilter`, to list only global or only local users.

A user who is not a member of any library, and is in no user group that is, can sign in and reach nothing. `onlyUsersInNoLibrary=true` finds them.

## Endpoint

```
/srv.asmx/GetAllUsers3
```

## Methods

- **GET** `/srv.asmx/GetAllUsers3?authenticationTicket=...&startingRowNumber=...&numberOfRow=...&...&onlyUsersInNoLibrary=...&lastLogonBefore=...&userScopeFilter=...`
- **POST** `/srv.asmx/GetAllUsers3` (form data)
- **SOAP** Action: `http://tempuri.org/GetAllUsers3`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |
| `startingRowNumber` | int | Yes | The first row to return, counted from `1`. `0` returns every row and `numberOfRow` is then not used. |
| `numberOfRow` | int | Yes | Number of rows per page. |
| `firstNameFilter` | string | No | Filter by first name. Empty for no filter. |
| `lastNameFilter` | string | No | Filter by last name. Empty for no filter. |
| `userNameFilter` | string | No | Filter by user name. Matched exactly, unless it contains `*`, which stands for any run of characters. Empty for no filter. |
| `emailFilter` | string | No | Filter by email address. Empty for no filter. |
| `authenticationSourceFilter` | string | No | Filter by authentication source. Empty for no filter. |
| `domainNameFilter` | string | No | The library that local users belong to, by name or as `~L<id>` with the library's id. Empty for no filter. `*` lists every local user, and `Acc*` the local users of the libraries whose names start with `Acc`; a pattern needs the right to list every user (administrators, User Managers). A name that is no library is refused with `4041`. |
| `userStatusFilter` | int | Yes | `-1` no filter, `0` disabled, `1` enabled. |
| `userTypeFilter` | int | Yes | `-1` no filter, `1` author, `2` reader. |
| `sortBy` | int | Yes | Sort column, as in `GetAllUsers2`: `0` default, `1` user name, `2` first name then last, `3` last name then first, `4` email, `5` status, `6` authentication source, `7` library, `8` user type, `9` last sign-in. With `9` ascending, those who never signed in come first, then the longest unused. |
| `sortAscending` | bool | Yes | `true` for ascending order. |
| `onlyUsersInNoLibrary` | bool | Yes | `true` returns only the users who belong to no library. `false` returns all users: the call is then `GetAllUsers2`. |
| `lastLogonBefore` | DateTime | No | Only the users whose last sign-in is before this date/time (`yyyy-MM-dd` or `yyyy-MM-ddTHH:mm:ss`; UTC values are converted to server local time). Those who never signed in are included: they are unused too. Empty, or left out over SOAP, for no filter. |
| `userScopeFilter` | int | No | `0` or left out: every user. `1`: global users only (no home library), the users Add Members can offer for any library. `2`: local users only. Any other value is refused with `4000`. With `domainNameFilter` naming a library, `1` lists nobody (a library's users are local). Since 9.0.322. |

## Response

### Success Response

The response of [GetAllUsers2](GetAllUsers2.md): a `<users>` collection, and `totalusercount` on the root with the number of users all the filters match, not the number on the page.

```xml
<response success="true" error="" totalusercount="2">
  <users>
    <User Domain="" UserID="2101" FirstName="Ada" LastName="Byron" Email="abyron@example.com" UserName="abyron" ... />
    <User Domain="" UserID="2102" FirstName="Alan" LastName="Hope" Email="ahope@example.com" UserName="ahope" ... />
  </users>
</response>
```

### Error Response

```xml
<response success="false" error="[ErrorCode] Error message" />
```

## Required Permissions

The permissions of `GetAllUsers2`.

## Example

### Request (POST)

```
POST /srv.asmx/GetAllUsers3 HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=abc123&startingRowNumber=1&numberOfRow=25&userStatusFilter=1&userTypeFilter=-1&sortBy=1&sortAscending=true&onlyUsersInNoLibrary=true
```

## Notes

- **What "belongs to a library" means.** The user is a member of a library, or is in a user group that is a member of one. This is the rule the server uses to decide whether a user is a library member.
- **AuthenticatedUsers does not count.** A library opened to the AuthenticatedUsers group, which holds every global user, is not one the user belongs to for this filter. Since 9.0.327; see [AuthenticatedUsers](rules/authenticated-users.md).
- **The built-in roles do not count.** Being in `[Administrators]` or another bracketed role group is not library membership; the system administrator account is listed if it is a member of no library.
- **Being a local user does not count by itself.** A user created in a library is listed if that library has not also been given the user as a member.
- **The other filters apply too.** `userStatusFilter=1` with `onlyUsersInNoLibrary=true` returns the enabled users who belong to nothing.
- **Never signed in, and unused since a date.** `sortBy=9&sortAscending=true` lists those who never signed in first (their `LastLogonDate` is empty), then everyone else from the longest unused. `lastLogonBefore=2026-01-01` keeps only the accounts not used since then, never-signed-in ones included; with `sortBy=9` they still come first. To list only those who never signed in, take the leading rows with an empty `LastLogonDate`.
- **totalusercount counts the filtered list**, with `lastLogonBefore` and `onlyUsersInNoLibrary` applied, not the page.
- **Which groups are the cause.** [GetGlobalGroups](GetGlobalGroups.md) returns `MemberOfLibraryCount` for each group; a group with `0` gives its users no library.

## Related APIs

- [GetAllUsers2](GetAllUsers2.md) - The same list without the membership filter
- [GetGlobalGroups](GetGlobalGroups.md) - The global groups, with how many libraries each is a member of
- [AddUserAsDomainMember](AddUserAsDomainMember.md) - Make a user a member of a library
- GetMembersWithoutAccess - Members of a library who cannot open its documents

## Error Codes

| `errorCode` | When |
|---:|---|
| `4000` | `sortBy`, `userStatusFilter` or `userTypeFilter` is not a known value |
| `4010` | `[901]` the ticket is expired or unknown |
| `4030` | The caller may not list users |
| `4041` | domainNameFilter names no library (or `~L<id>` an id that is no library); `Library not found` |

## Since

- **9.0 (2026-10-09):** the call, with `onlyUsersInNoLibrary`.
- **9.0 (2026-11-06):** `lastLogonBefore`, and `sortBy=9` (last sign-in) on this call and on GetAllUsers1, GetAllUsers2 and GetAllUsersWithoutDetails.

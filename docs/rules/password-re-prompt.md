# Actions that ask for the password again

Some actions can be set to need the user's password again, even though the user is signed in. This page says
which actions, how a caller presents the password, and what the server answers when it has not been presented.

## The rule

An action under the **password re-prompt policy** is carried out only for a session whose user **presented
their password recently**. "Recently" is a number of seconds set per action. No action takes a password
parameter for this: the caller presents the password with [RenewTicket](../RenewTicket.md), which renews the
same ticket, and then calls the action.

When the password was not presented recently enough, the action is refused with error code **`4031`** and
nothing is changed.

## Which actions

The policy is switched on per action in the
[authentication and password policy](../uiInternals/SetAuthenticationAndPasswordPolicy.md). Each action has its
own number of seconds.

| Policy switch | Seconds setting | Default | Operations |
|---|---|---:|---|
| `DomainDelete` | `DomainDeleteSeconds` | 300 | [DeleteDomain](../DeleteDomain.md) |
| `OnDelete` | `OnDeleteSeconds` | 300 | [DeleteDocument](../DeleteDocument.md), [DeleteFolder](../DeleteFolder.md), [DisposeItem](../DisposeItem.md) |
| `UserDelete` | `UserDeleteSeconds` | 300 | [DeleteUser](../DeleteUser.md) |
| `SecurityApply` | `SecurityApplySeconds` | 180 | [SetAccessList](../SetAccessList.md), [ApplyInheritedAccessList](../ApplyInheritedAccessList.md) |
| `OnOwnerChange` | `OnOwnerChangeSeconds` | 180 | [SetOwner](../SetOwner.md) |
| `OnClassify` | `OnClassifySeconds` | 180 | [SetClassificationLevel](../SetClassificationLevel.md) |
| `OnReviewTask` | `OnReviewTaskSeconds` | 60 | [SetTaskApprovalStatus](../SetTaskApprovalStatus.md) |

A seconds value is kept between 15 and 900.

[DeleteUser1](../DeleteUser1.md) takes the password itself and is not under this rule.

## When the password counts as presented

The server keeps one time per session: when credentials were last presented for it.

| What happened | Effect on that time |
|---|---|
| Sign-in with a password ([AuthenticateUser](../AuthenticateUser.md), the sign-in page) | Set to now |
| [RenewTicket](../RenewTicket.md) with the user's name, password and the ticket | Set to now; the ticket stays the same |
| Sign-in through an OpenID Connect provider | Set to the time the user signed in **at the provider** (its `auth_time`). When the provider does not say: now if the sign-in asked for a fresh one (`reauthenticate=true`), otherwise it does not count as presented |
| Any other call | Unchanged |

The time belongs to the session, not to the user: signing in on another device does not help a session that is
already open elsewhere.

A WebDAV session and an Office edit session are made from another session without a password. They never count
as having presented one, so the actions above are refused for them while the policy is on.

**WebDAV does not ask the policy for deleting**, as in 8.7. A WebDAV `DELETE`, and a `COPY` or `MOVE` that
removes what is at the destination, are carried out whatever `OnDelete` says: a mapped drive or an editor has no
way to ask for the password, so with the policy on every WebDAV delete was refused (9.0.316 to 9.0.324). The web
services still ask it.

## What a client does

1. Read the policy ([GetAuthenticationAndPasswordPolicy](../uiInternals/GetAuthenticationAndPasswordPolicy.md)) to know which actions are under it.
2. Before such an action, ask the user for their password and call `RenewTicket` with the user name, the password and the current ticket.
3. Call the action.
4. If the action answers `4031`, the time has run out: ask again and repeat from step 2.

A long run of calls, such as deleting many selected documents, can outlast the seconds of its action. The
calls after that point answer `4031`; the client asks for the password again and goes on with the rest.

```xml
<response success="false" errorCode="4031"
          error="This action requires your password to be confirmed again. Your password was last confirmed more than 300 seconds ago. Confirm your password and repeat the action." />
```

## A wrong password ends the session

When `RenewTicket` is called with a ticket and the name of that ticket's own user, and the credentials are
refused, **the session is ended**. Whoever holds a ticket but not the password does not keep the session to
try again. The user signs in anew.

A refusal by the license (the user count is reached) does not end the session.

## Who the rule does not apply to

| Caller | Behaviour |
|---|---|
| Server with Windows authentication | The policy does not apply: there is no infoRouter password to ask for. |
| User of an OpenID Connect provider | The policy applies. The password is presented at the provider: send the browser to `/oidc/login/{provider}?reauthenticate=true&returnUrl=...`, which asks the provider for a fresh sign-in and starts a new session. The ticket changes; read it with [isValidTicket](../isValidTicket.md). |
| Guest (no user) | Not asked; the actions refuse a guest by their own rules. |
| The system administrator account | The policy applies as to any user. |

## For integrations

A program that signs in once and deletes an hour later is refused with `4031` when the policy is on for that
action. It calls `RenewTicket` with its credentials before the protected calls, or signs in again.

## Where in the code

`IRNET/PasswordRePrompt.cs` makes the check; `IRBase/Models/PasswordRepromptActions.cs` holds the switches and
the seconds; the session's time is `SESSIONS.SESSIONSTARTTIME`.

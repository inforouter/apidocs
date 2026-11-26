# Who may change an administrator's account

A User Manager manages users. An administrator is a user. This page says where the one stops short of the
other.

## The rule

The `sysadmin` account and every member of `[Administrators]` are changed by **administrators only**. A User
Manager, or the manager of the library a local administrator belongs to, may read such an account and may
manage every other user, but may not change the account, act in its name or take its work. Reading is not
guarded; a change is.

## What counts as changing the account

| Action | Operations |
|---|---|
| Name, authentication source, status, type | UpdateUserProfile, ChangeUserStatus, ChangeUserType |
| E-mail, mobile number, preferences | UpdateUserContactInfo, UpdateUserContactInfo1, UpdateUserEmail, UpdateUserEmail1, UpdateUserPreferences |
| Password | ChangeUserPassword |
| Delete | DeleteUser, DeleteUser1 |
| Task redirection: set, remove, reroute | SetUserTaskRedirection, RemoveUserTaskRedirection, RerouteUserTaskRedirection |
| Property set rows on the user | ApplyPropertySetToUser and the row calls for users |
| Taking the account's work | Every Transfer call with an administrator as the from-user: tasks, checkouts, ownerships, subscriptions, memberships, manager roles |

## Who passes, and the exceptions

- An **administrator**: the `sysadmin` account or a member of `[Administrators]`.
- The account **itself**, for what any user may do to their own account (ChangeUserPassword1 with the current
  password; the e-mail address with the current password too, UpdateUserEmail1 and UpdateUserContactInfo1;
  mobile number, preferences).
- **Rerouting** an administrator's tasks: also the user those tasks are currently redirected to, who passes
  them on; that recipient is the administrator's own choice.
- **Giving** work to an administrator (a transfer with an administrator as the to-user) is not guarded.
- Two further guards sit beside this one: a non-administrator may not make **themselves** a library manager,
  by appointment or by transfer; and a transfer of group memberships leaves the **role groups** (ids up to
  1000) behind unless an administrator runs it, so nobody acquires a role by inheriting another user's groups.

## The other role holders

The same actions, the transfers excepted, are guarded on every user who holds an administrative role: a member
of `[User Managers]`, `[Audit Managers]`, `[Policy Managers]`, `[R&D Managers]` or `[Search Administrators]`
(the groups with an id up to 1000). Such an account is changed by an administrator, by the account itself, or
by a user who holds **every role the account holds**. A User Manager therefore manages plain users and other
User Managers as before, and manages a Policy Manager only when they are a Policy Manager too. The roles are
given by administrators only, and the account of a role holder follows the role. Anyone else is answered
`4030` "Access denied. The account of a user who holds an administrative role can be changed only by
administrators or by users who hold the same roles." Reading the account, and transferring its work, are not
guarded; a transfer leaves the role groups behind in any case.

## What the server answers

`4030` "Access denied. Only administrators can change an administrator's account." The check runs before the
user is looked up by name, so it does not tell whether a name exists. GetUserTaskRedirectionsFrom, a read, is
caught by the same guard for the time being (open item 37 of the role review).

## For developers

- The rule: `IRSecurity.AccessAllowedforAdminFunctionsAsync` with `ChangesTheAccount` and
  `IsAdministratorAccountAsync` (`IRNET/IRSecurity.cs`); the transfer guard in `UserTakeOverOperations`;
  the self-appointment guard in `DomainExtensions.SetDomainManagerAsync`.
- The role holders: `HoldsARoleTheCallerLacksAsync` in the same method; tests `RoleHolderAccountApiTests`.
- Tests: `AdministratorAccountApiTests`, `TransferOwnershipApiTests`,
  `DomainBatch2ApiTests.AddManagerToDomain_AUserManagerAppointingThemselves_IsRefused`.
- Role pages: [Administrators](../AdministratorsRole.md), [User Managers](../UserManagersRole.md).

## Since

- **9.0 (2026-10-14):** the guard. Before it only the `sysadmin` account itself was protected: a User Manager
  could reset any other administrator's password and sign in as them.
- **9.0.200 (2026-10-28):** rerouting an administrator's tasks joined the guard.
- **9.0.300 (2026-11-25):** the accounts of the other role holders are guarded.

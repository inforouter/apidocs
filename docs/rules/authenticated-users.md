# The AuthenticatedUsers group: every signed-in user

How do I open a library, a folder or a document to everyone who signs in, without opening it to guests? Give
the AuthenticatedUsers group a right on it. This page says who is in the group, what can and cannot be done
with it, and what the upgrade does with it.

## The rule

infoRouter keeps one global user group, **AuthenticatedUsers**, with every global user in it, and nobody else.
The server keeps the membership itself: a new global user is in the group from the moment they are created, and
nobody adds or removes a member by hand. In everything else it is an ordinary global group. It can be made a
library member, given any right in an access list (No Access included), assigned a task or subscribed, and
whatever it is given, every global user has.

## Who is a member

| Account | In the group |
|---|---|
| A global user (one that belongs to no library) | Yes, from the moment they are created |
| A library's local user | No. A local user is managed by their library, and is not one of "everyone" |
| The system account (SYS) | No, it is not a person |
| An anonymous caller | No, a guest never signs in |

Disabling a user does not take them out of the group; a disabled user cannot sign in, so nothing reaches them.

## What can and cannot be done with it

- **Members are not changed by hand.** [AddUsergroupMember](../AddUsergroupMember.md) and
  [RemoveUsergroupMember](../RemoveUsergroupMember.md) refuse it with `4000`. Whoever may not change the group's
  members at all is refused with `4030` first.
- **It keeps its name and cannot be deleted.** [UpdateUserGroupName](../UpdateUserGroupName.md),
  [UpdateUserGroupName1](../UpdateUserGroupName1.md) with a new name, and [DeleteUsergroup](../DeleteUsergroup.md)
  are refused with `4000`, as for the built-in role groups. The server knows the group by its name.
- **Whether its members are shown can change.** UpdateUserGroupName1 with the same name and `showMembers` changes
  only that. The group starts with its members hidden: its member list is every user.
- **A transfer of group memberships leaves it alone.** TransferUserGroupMemberships does not move it: the old
  user stays in it while they are a global user, and the new one is in it already if they are one.
- **A library's local group of the same name** is an ordinary local group. Only the global one is kept.

## Member lists show the group, not its users

A library with AuthenticatedUsers as a member has every global user in it. The lists of who is in a library do
not spell that out, or a library opened to everyone would let anyone list, and look up, every user:

| Call | What it does with the group |
|---|---|
| [GetDomainMembers](../GetDomainMembers.md) | Lists the group once, as any member group |
| [GetDomainUsers](../GetDomainUsers.md), [GetDomainUsers1](../GetDomainUsers1.md), GetMembersWithoutAccess | Leave out the users who are members only through the group |
| [GetCoWorkers](../GetCoWorkers.md), [GetCoWorkers1](../GetCoWorkers1.md) | A library either user is in only through the group does not make them co-workers |
| Looking another user up ([GetUser](../GetUser.md), [GetManagedDomainsByUser](../GetManagedDomainsByUser.md), [GetUserTaskRedirectionTo](../GetUserTaskRedirectionTo.md)) | The same: sharing such a library does not let a user look the other up |
| [GetAllUsers3](../GetAllUsers3.md) with `onlyUsersInNoLibrary` | A library opened to the group is not one the user belongs to |

Access is not affected: the library's permission checks count membership through the group as they count any
group's. [Which libraries a caller can reach](libraries-reach.md) holds for it as for any other member group.

## Form Templates

The upgrade to 9.0.327 makes the group a member of the **Form Templates** library and gives it **Read** on
everything in it. Every signed-in global user can then open the form templates whether or not the library
allows anonymous access; anonymous access needs the licence's Anonymous Access, and turning it off no longer
locks the users out of the templates ([Documents made from forms and templates](documents-from-forms.md#who-may-use-a-template)
says why they must be able to read them).

- **The entries already there stay.** An access list is shared and the security history refers to it, so none
  is changed: each list used in the library that has no entry for the group is copied, with the group's Read
  entry added, and the items that used it use the copy.
- **The change is in the security history**, applied by the system account on the library's root folder, with
  the number of items it reached; a folder or document with a list of its own has its own row, as for any
  change made on a folder.
- **A list that gives all library members more than Read is left as it was.** A group's entry is read before
  the Library Members entry, so the group's Read would take the higher right from every member. The upgrade
  names each such list in its output, and a library manager can add the group to it by hand.
- **Local users of other libraries are not in the group.** They read Form Templates only while it allows
  anonymous access, or when it is given to them some other way.

## The upgrade

The 9.0.327 upgrade step makes the group, or takes over a global group a customer already made under that name:
its id and everything that refers to it (library memberships, access list entries, tasks, subscriptions) stay.
Its members are brought to exactly the global users, the ones that were not global users taken out, and its
member list is hidden. Then it sets up Form Templates as above. The step can run again: it only adds what is
missing and removes what does not belong.

## What the server answers

| Request | Answer |
|---|---|
| Add a member to the group, or remove one | `4000`: "infoRouter keeps the membership of the AuthenticatedUsers group itself" |
| Rename the group | `4000`, system user groups cannot be renamed |
| Delete the group | `4000`, system user groups cannot be deleted |
| Any of these by a caller who may not manage the group | `4030` |

## For developers

- The name: `IRConstants.AuthenticatedUsersGroupName`; the group is found by name and `DomainId` 0
  (`UserGroupStore.GetAuthenticatedUsersGroupIdAsync`), not by an id: ids up to 1000 are read as administrative
  roles.
- Membership: `InfoRouter.CreateUserAsync` adds a new global user in the transaction that creates them. Guards
  in `UsergroupOperations` (add member, rename, delete) and `UsergroupExtensions.RemoveMemberAsync`;
  `UserTakeOverOperations.TransferUsergroupMembershipsAsync` skips the group.
- Member lists: `PlayerStore.GetAllDomainUsersAsync` and `GetUserCoWorkersAsync`;
  `DomainMembersStore.GetUserIdsWithAnyMembershipAsync` (users in no library) and `GetCoWorkerLibraryIdsAsync`
  (`UserOperations.IsCoWorkerAsync`). The permission check, `DomainMembersStore.IsDomainMemberAsync`, counts the
  group.
- The upgrade step: `PatchLibrary` `Update_9_0_327`.
- Tests: `AuthenticatedUsersGroupApiTests`.

## Since

- **9.0.327 (2026-12-15):** the group. Before, opening a library to every signed-in user took anonymous access,
  which also opens it to guests, or a global group an administrator had to keep up to date by hand.

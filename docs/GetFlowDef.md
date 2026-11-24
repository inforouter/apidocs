# GetFlowDef API

**Available in:** infoRouter 8.7 and 9.x

Returns the complete definition of a workflow, including all step definitions and their task definitions.

## Endpoint

```
/srv.asmx/GetFlowDef
```

## Methods

- **GET** `/srv.asmx/GetFlowDef?AuthenticationTicket=...&DomainName=...&WorkflowName=...`
- **POST** `/srv.asmx/GetFlowDef` (form data)
- **SOAP** Action: `http://tempuri.org/GetFlowDef`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `AuthenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |
| `DomainName` | string | Yes | Name of the domain/library that owns the workflow definition. |
| `WorkflowName` | string | Yes | Name of the workflow definition to retrieve. |

## Response

### Success Response

```xml
<response success="true">
  <FlowDef
    FlowDefID="126"
    FlowName="ContractApproval"
    DomainId="45"
    DomainName="Corporate"
    ActiveFolderPath="/Corporate/Contracts"
    RequiresStartUpPlayers="false"
    Active="true"
    OnEndMoveToPath="/Corporate/Archive"
    OnEndEventUrl="https://erp.example.com/workflow-complete"
    Hide="False">
    <StepDef StepNumber="1" StepName="Review" OnStartMoveToFolderId="0" OnStartMoveToFolderPath="">
      <TaskDefs>
        <TaskDef
          TaskDefId="55"
          TaskName="LegalReview"
          DeadLine="48"
          RequiredAssigneeCount="0"
          SuperVisorId="7"
          SuperVisorName="John Smith"
          SupervisorNotificationOnDue="-1"
          Priority="5"
          AllowedStartTimeSpan="0"
          ReminderTimeSpan="0"
          righttype="2"
          OnCompleteNotice="False">
          <Requirements>
            <Requirement Name="LastestVersionRead" Definition="" RefObjectId="0" />
          </Requirements>
          <RightType RightTypeId="2" RightTypeName="READ" RightTypeText="Read Only" />
          <Permissions>
            <Permission Name="EditDocument" Value="False" />
            <Permission Name="ChangeFinishdate" Value="False" />
            <Permission Name="Postpone" Value="False" />
            <Permission Name="ChangePriority" Value="False" />
            <Permission Name="EditNextStep" Value="False" />
            <Permission Name="EditAllSteps" Value="False" />
          </Permissions>
          <instruction>Please review the contract carefully.</instruction>
          <AssigneeList>
            <Users>
              <User exists="true" UserID="12" Domain="" UserName="jane.doe" FirstName="Jane" LastName="Doe" Email="jane.doe@example.com" />
            </Users>
            <UserGroups>
              <group id="3" name="Legal" />
            </UserGroups>
            <SpecialUserRoles>
              <SpecialUserRole RoleId="-5" RoleDescription="DocumentOwner" />
            </SpecialUserRoles>
          </AssigneeList>
        </TaskDef>
      </TaskDefs>
    </StepDef>
    <Supervisors>
      <User id="7" UserName="john.smith" FullName="John Smith" />
    </Supervisors>
  </FlowDef>
</response>
```

### Error Response

```xml
<response success="false" error="Session expired or invalid ticket" errorCode="4010" />
```

## FlowDef Attributes

| Attribute | Description |
|-----------|-------------|
| `FlowDefID` | Unique numeric identifier of the workflow definition. |
| `FlowName` | Name of the workflow definition. |
| `DomainId` | Numeric ID of the owning domain/library. |
| `DomainName` | Name of the owning domain/library. |
| `ActiveFolderPath` | Full infoRouter path of the folder where the workflow is active. |
| `RequiresStartUpPlayers` | `true` if the workflow requires startup players to be assigned at submission time. |
| `Active` | `true` if the workflow is currently active and accepting new submissions. |
| `OnEndMoveToPath` | Path documents are moved to when the workflow completes. Empty string if disabled. |
| `OnEndEventUrl` | Webhook URL called when the workflow completes. Empty string if disabled. See [CreateFlowDef3](CreateFlowDef3.md) for how the URL is called. |
| `Hide` | `True` if the workflow is hidden from the folder UI. |

The `<Supervisors>` element lists the workflow-level supervisors: `<User id="..." UserName="..." FullName="..."/>` and `<Group id="..." GroupName="..." DomainName="..."/>`. Send a user back to UpdateWorkflowDefinition by its `UserName` (or as `~U<id>`).

## StepDef Attributes

| Attribute | Description |
|-----------|-------------|
| `StepNumber` | Numeric order of the step (1-based). |
| `StepName` | Display name of the step. |
| `OnStartMoveToFolderId` | Folder the document is moved to when the step starts. `0` if none. |
| `OnStartMoveToFolderPath` | Path of that folder, as UpdateWorkflowStepDef takes it. Empty if none. |

UpdateWorkflowStepDef keeps the on-start folder when `onStartMoveToFolderPath` is left out, so a step can be renamed without sending it.

## TaskDef Attributes

| Attribute | Description |
|-----------|-------------|
| `TaskDefId` | Unique numeric identifier of the task definition. |
| `TaskName` | Display name of the task. |
| `DeadLine` | Number of hours from task creation until the task is due. `0` means no deadline. |
| `RequiredAssigneeCount` | Assignee selection mode: `0` = all must complete, `1` = auto-select one, `2` = assign to all, one is enough. |
| `SuperVisorId` | User ID of the task supervisor. `0` if none. |
| `SuperVisorName` | Full name of the task supervisor. |
| `SupervisorNotificationOnDue` | Days relative to the task due date when the task supervisor (`SuperVisorId`) is notified: negative = before due (`-1` = one day before), `0` = at the due date, positive = after. Only sent if `SuperVisorId` > 0. The same notice also goes to the workflow's supervisors (users and group members). A task without its own supervisor sends none. |
| `Priority` | Task priority: `0` = none, `1` = low, `5` = normal, `10` = high, `11` = urgent. |
| `AllowedStartTimeSpan` | Hours before due date that define the earliest the task can be started. `0` means no restriction. |
| `ReminderTimeSpan` | Hours before due date when the assignee receives a reminder notification. `0` to disable. |
| `righttype` | The right the task gives its assignee on the document while the task is open (`0`=NOACCESS … `6`=FULLCONTROL), as AddFlowTaskDef and UpdateWorkflowTaskDef take it. Also written as the `<RightType>` element, the same way a task writes it. |
| `OnCompleteNotice` | `True` or `False`, as AddFlowTaskDef and UpdateWorkflowTaskDef take it. Tasks created from the definition carry the same value in their `<OnCompleteNotice>` element. |

Both `righttype` and `OnCompleteNotice` are written with the names UpdateWorkflowTaskDef takes, so a `<TaskDef>` read here can be sent back as it stands; both reset when left out of an update.

## TaskDef Child Elements

### `<Requirements>`
Lists completion requirements. Each `<Requirement>` element has:
- `Name` -" Requirement type (e.g. `LastestVersionRead`, `Edit`, `Comments`, `Approval`, `SOXReview`, `ISOReview`).
- `Definition` -" Supplemental definition text (used for some requirement types).
- `RefObjectId` -" Referenced object ID (used for some requirement types).

### `<RightType>`
Describes the minimum document access right required for this task. Attributes:
- `RightTypeId` — Numeric right type value (`0`=NOACCESS, `1`=LIST, `2`=READ, `3`=ADD, `4`=ADDREAD, `5`=CHANGE, `6`=FULLCONTROL).
- `RightTypeName` — C# enum member name (e.g. `READ`, `CHANGE`, `FULLCONTROL`).
- `RightTypeText` — Localized display label of the right type.

### `<Permissions>`
Six named boolean permissions for the task assignee:
- `EditDocument` -" Assignee may edit the document.
- `ChangeFinishdate` -" Assignee may change the finish date.
- `Postpone` -" Assignee may change the due date.
- `ChangePriority` -" Assignee may change the task priority.
- `EditNextStep` -" Assignee may change next-step routing.
- `EditAllSteps` -" Assignee may change routing for all remaining steps.

### `<instruction>`
Free-text instruction for the task assignee.

### `<AssigneeList>`
Contains three sub-elements:
- `<Users>` -" Individual users (`<User exists="true" UserID="..." Domain="..." UserName="..." FirstName="..." LastName="..." Email="..." .../>`).
- `<UserGroups>` -" User groups (`<group id="..." name="..."/>`).
- `<SpecialUserRoles>` -" Special roles such as document owner or submitter (`<SpecialUserRole RoleId="..." RoleDescription="..."/>`). RoleId `-5` = DocumentOwner (the document owner at submit time), `-8` = Submitter.

## Required Permissions

An authenticated user who can reach the library named: a member of it, anybody when the library allows anonymous access, or a role that administers it. That is the rule [GetWorkflowDefinitions](GetWorkflowDefinitions.md) applies to the library it is given. A library the caller cannot reach is answered as a library that is not there, `4041`. Anonymous access is not permitted.

## Example

### GET Request

```
GET /srv.asmx/GetFlowDef
    ?AuthenticationTicket=3f7a1b2c-4d5e-6f7a-8b9c-0d1e2f3a4b5c
    &DomainName=Corporate
    &WorkflowName=ContractApproval
HTTP/1.1
Host: yourserver
```

### POST Request

```
POST /srv.asmx/GetFlowDef HTTP/1.1
Host: yourserver
Content-Type: application/x-www-form-urlencoded

AuthenticationTicket=3f7a1b2c-4d5e-6f7a-8b9c-0d1e2f3a4b5c&DomainName=Corporate&WorkflowName=ContractApproval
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

Reads one definition with its steps and their task definitions. This is where the `FlowDefID` and
`TaskDefId` values the other operations take come from.

```javascript
const root = await call('GetFlowDef', {
  authenticationTicket: ticket,
  DomainName: 'Public',
  WorkflowName: 'Invoice approval'
});

const flowDef = root.querySelector('FlowDef');
console.log(flowDef.getAttribute('FlowDefID'), flowDef.getAttribute('Active'));

for (const step of root.querySelectorAll('StepDef')) {
  console.log(step.getAttribute('StepNumber'), step.getAttribute('StepName'));
  for (const taskDef of step.querySelectorAll('TaskDef')) {
    console.log('  ', taskDef.getAttribute('TaskDefId'), taskDef.getAttribute('TaskName'));
  }
}
```

## Notes

- The response always includes the full set of step and task definitions.
- To list all workflows for a domain without step detail, use [GetDomainFlows](GetDomainFlows.md).
- To list workflows active on a specific folder, use [GetFolderFlows](GetFolderFlows.md).

## Related APIs

- [GetDomainFlows](GetDomainFlows.md) -" List all workflow definitions for a domain (without step detail).
- [GetFolderFlows](GetFolderFlows.md) -" List workflow definitions active on a specific folder.
- [CreateFlowDef](CreateFlowDef.md) -" Create a new workflow definition.
- [ActivateFlowDef](ActivateFlowDef.md) -" Activate a workflow definition.
- [DeactivateFlowDef](DeactivateFlowDef.md) -" Deactivate a workflow definition to allow changes.
- [AddFlowStepDef](AddFlowStepDef.md) -" Add a step to a workflow definition.
- [AddFlowTaskDef](AddFlowTaskDef.md) -" Add a task definition to a workflow step.
- [DeleteWorkflow](DeleteWorkflow.md) -" Permanently delete a workflow definition.

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is expired or unknown |
| `4000` | no definition by that name in the library |
| `4030` | the caller may not see that library |
| `HTTP 400` | a required string parameter was empty; refused by model binding, so there is no error document |

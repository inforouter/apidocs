---
search:
  exclude: true
---

# GetLibraryRunningWorkflows API

**Available in:** infoRouter 9.0 and later (9.0.322)

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Returns every workflow running in a library, or in every library the caller administers, each as it was submitted: its own steps (past, active and future,
copied from the definition when the document was submitted, so later changes to the definition do not show) and
every task of each step. Each `<Workflow>` is the one [GetDocumentWorkflow](../GetDocumentWorkflow.md) answers for a
single document, so a library-wide check (a stuck workflow, the steps still to come) needs one call instead of one
per document. It only reads.

## Endpoint

```
/api/UIInternals/GetLibraryRunningWorkflows
```

## Methods

- **GET** `/api/UIInternals/GetLibraryRunningWorkflows?authenticationTicket=...&domainName=...`
- **GET** `/api/UIInternals/GetLibraryRunningWorkflows?authenticationTicket=...` (every library)
- **POST** `/api/UIInternals/GetLibraryRunningWorkflows` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket of an administrator or a manager of the library. |
| `domainName` | string | No | The library. Empty or left out: every library for an administrator, the libraries they manage for a library manager. Up to 9.0.329 it was required, and a request without it was answered HTTP 400. |

---

## Response

### Success Response

```xml
<response success="true">
  <Workflows count="1">
    <Workflow>
      <WorkflowId>42</WorkflowId>
      <WorkflowName>Document Approval</WorkflowName>
      <WorkflowDefId>7</WorkflowDefId>
      <DocumentId>1023</DocumentId>
      <DomainId>3</DomainId>
      <DomainName>Contracts</DomainName>
      <!-- ... dates, submitter, supervisors, on-end settings ... -->
      <Steps>
        <Step>
          <StepNumber>1</StepNumber>
          <StepName>Review</StepName>
          <StepStatus>Active</StepStatus>
          <!-- ... -->
          <Tasks><Task><!-- every task field --></Task></Tasks>
        </Step>
        <Step>
          <StepNumber>2</StepNumber>
          <StepName>Approve</StepName>
          <StepStatus>Future</StepStatus>
          <Tasks><Task><!-- ... --></Task></Tasks>
        </Step>
      </Steps>
    </Workflow>
  </Workflows>
</response>
```

`count` is the number of `<Workflow>` elements. Workflows are in the order they were submitted, oldest first,
across the libraries when there are several. `DomainName` is the name of the library the workflow's document is
in; it is sent by this operation only (since 9.0.330), not by `GetDocumentWorkflow`. A document in a recycle bin
is in no library, and its workflow is not listed. Every workflow is read in full and the list is not paged, so
the call for every library takes as long as the calls for each library together.
Finished workflows are not listed. Every field is described on [GetDocumentWorkflow](../GetDocumentWorkflow.md).
The steps still to come are those with `StepStatus` `Future`.

### Error Response

```xml
<response success="false" error="Only the system administrators and library managers can perform this operation." errorCode="4030" />
```

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is expired or unknown, or there is no ticket |
| `4030` | the caller is neither an administrator nor a manager of the library; a library they do not manage answers the same whether it exists or not. Without `domainName`: the caller is not an administrator and manages no library |
| `4041` | (administrators) no library named `domainName` |

---

## Required Permissions

**Administrators and the library's managers.** Without `domainName` an administrator gets every library and a
library manager the libraries they manage.

---

## Example

```
GET /api/UIInternals/GetLibraryRunningWorkflows?authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301&domainName=Contracts HTTP/1.1
```

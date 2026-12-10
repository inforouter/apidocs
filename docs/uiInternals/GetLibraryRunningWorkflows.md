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

Returns every workflow running in a library, each as it was submitted: its own steps (past, active and future,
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
- **POST** `/api/UIInternals/GetLibraryRunningWorkflows` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket of an administrator or a manager of the library. |
| `domainName` | string | Yes | The library. |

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

`count` is the number of `<Workflow>` elements. Workflows are in the order they were submitted, oldest first.
Finished workflows are not listed. Every field is described on [GetDocumentWorkflow](../GetDocumentWorkflow.md).
The steps still to come are those with `StepStatus` `Future`.

### Error Response

```xml
<response success="false" error="Only the system administrators and library managers can perform this operation." errorCode="4030" />
```

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is expired or unknown, or there is no ticket |
| `4030` | the caller is neither an administrator nor a manager of the library; a library they do not manage answers the same whether it exists or not |
| `4041` | (administrators) no library named `domainName` |

---

## Required Permissions

**Administrators and the library's managers.**

---

## Example

```
GET /api/UIInternals/GetLibraryRunningWorkflows?authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301&domainName=Contracts HTTP/1.1
```

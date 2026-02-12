# 📝 KQL Queries — Logic Apps Dashboard

All KQL queries used in the Logic Apps Dashboard workbook are documented below for reference, reuse, or customization.

> **Data source:** These queries are written for **Log Analytics Workspace** (`AzureDiagnostics` table). The workbook itself uses the default (v1) Application Insights `traces` table. These are provided as Log Analytics equivalents.

---

## 📊 Overview Tab

### Total Workflow Runs

Returns the total count of Logic App Standard workflow executions.

```kql
let LANameParameter = '{LaName}';
let hasFilter = LANameParameter != '';
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.WEB"
| where Category == "WorkflowRuntime"
| where OperationName == "Microsoft.Logic/workflows/workflowRunCompleted"
| extend LogicApp = tostring(split(resource_workflowName_s, '/')[0])
| where not(hasFilter) or LogicApp in~(split(LANameParameter,','))
| summarize ['Total Runs'] = count()
```

---

### Succeeded Runs

Returns the count of succeeded workflow executions.

```kql
let LANameParameter = '{LaName}';
let hasFilter = LANameParameter != '';
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.WEB"
| where Category == "WorkflowRuntime"
| where OperationName == "Microsoft.Logic/workflows/workflowRunCompleted"
| extend LogicApp = tostring(split(resource_workflowName_s, '/')[0])
| extend WorkflowStatus = tostring(status_s)
| where not(hasFilter) or LogicApp in~(split(LANameParameter,','))
| where WorkflowStatus == "Succeeded"
| summarize ['Succeeded'] = count()
```

---

### Failed Runs

Returns the count of failed workflow executions.

```kql
let LANameParameter = '{LaName}';
let hasFilter = LANameParameter != '';
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.WEB"
| where Category == "WorkflowRuntime"
| where OperationName == "Microsoft.Logic/workflows/workflowRunCompleted"
| extend LogicApp = tostring(split(resource_workflowName_s, '/')[0])
| extend WorkflowStatus = tostring(status_s)
| where not(hasFilter) or LogicApp in~(split(LANameParameter,','))
| where WorkflowStatus == "Failed"
| summarize ['Failed'] = count()
```

---

### Cancelled Runs

Returns the count of cancelled workflow executions.

```kql
let LANameParameter = '{LaName}';
let hasFilter = LANameParameter != '';
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.WEB"
| where Category == "WorkflowRuntime"
| where OperationName == "Microsoft.Logic/workflows/workflowRunCompleted"
| extend LogicApp = tostring(split(resource_workflowName_s, '/')[0])
| extend WorkflowStatus = tostring(status_s)
| where not(hasFilter) or LogicApp in~(split(LANameParameter,','))
| where WorkflowStatus == "Cancelled"
| summarize ['Cancelled'] = count()
```

---

### Execution Status Distribution

Returns the count of workflow runs grouped by status (pie chart).

```kql
let LANameParameter = '{LaName}';
let hasFilter = LANameParameter != '';
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.WEB"
| where Category == "WorkflowRuntime"
| where OperationName == "Microsoft.Logic/workflows/workflowRunCompleted"
| extend LogicApp = tostring(split(resource_workflowName_s, '/')[0])
| extend WorkflowStatus = tostring(status_s)
| where not(hasFilter) or LogicApp in~(split(LANameParameter,','))
| summarize Count = count() by WorkflowStatus
| render piechart
```

---

### Execution Trend Over Time

Returns daily count of workflow runs grouped by status (time chart).

```kql
let LANameParameter = '{LaName}';
let hasFilter = LANameParameter != '';
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.WEB"
| where Category == "WorkflowRuntime"
| where OperationName == "Microsoft.Logic/workflows/workflowRunCompleted"
| extend LogicApp = tostring(split(resource_workflowName_s, '/')[0])
| extend WorkflowStatus = tostring(status_s)
| where not(hasFilter) or LogicApp in~(split(LANameParameter,','))
| summarize Count = count() by bin(TimeGenerated, 1d), WorkflowStatus
| render timechart
```

---

## 🔴 Failures Tab

### Failures by Workflow

Returns the count of failed runs grouped by workflow name (bar chart).

```kql
let LANameParameter = '{LaName}';
let hasFilter = LANameParameter != '';
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.WEB"
| where Category == "WorkflowRuntime"
| where OperationName == "Microsoft.Logic/workflows/workflowRunCompleted"
| extend LogicApp = tostring(split(resource_workflowName_s, '/')[0])
| extend Workflow = tostring(resource_workflowName_s)
| extend WorkflowStatus = tostring(status_s)
| where WorkflowStatus == "Failed"
| where not(hasFilter) or LogicApp in~(split(LANameParameter,','))
| summarize Count = count() by Workflow
| sort by Count desc
| render barchart
```

---

### Failure Trend Over Time

Returns daily count of failed workflow runs over time (time chart).

```kql
let LANameParameter = '{LaName}';
let hasFilter = LANameParameter != '';
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.WEB"
| where Category == "WorkflowRuntime"
| where OperationName == "Microsoft.Logic/workflows/workflowRunCompleted"
| extend LogicApp = tostring(split(resource_workflowName_s, '/')[0])
| extend WorkflowStatus = tostring(status_s)
| where WorkflowStatus == "Failed"
| where not(hasFilter) or LogicApp in~(split(LANameParameter,','))
| summarize Count = count() by bin(TimeGenerated, 1d)
| render timechart
```

---

### Failed Workflow Runs — Detail

Returns a detailed list of failed workflow runs with run IDs and tracking info.

```kql
let LANameParameter = '{LaName}';
let hasFilter = LANameParameter != '';
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.WEB"
| where Category == "WorkflowRuntime"
| where OperationName == "Microsoft.Logic/workflows/workflowRunCompleted"
| extend LogicApp = tostring(split(resource_workflowName_s, '/')[0])
| extend Workflow = tostring(resource_workflowName_s)
| extend WorkflowRunId = tostring(workflowId_s)
| extend ClientTrackingId = tostring(clientTrackingId_s)
| extend WorkflowStatus = tostring(status_s)
| where WorkflowStatus == "Failed"
| where not(hasFilter) or LogicApp in~(split(LANameParameter,','))
| project TimeGenerated, LogicApp, Workflow, WorkflowRunId, ClientTrackingId, WorkflowStatus
| sort by TimeGenerated desc
```

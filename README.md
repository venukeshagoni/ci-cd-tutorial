# 🚀 Journey to Salesforce - Agentforce Live Demo Guide

## Build an Employee Leave Assistant using Salesforce + Agentforce

**Presenter:** Venu Keshagoni
**Duration:** 60 Minutes

---

# Agenda

1. Create Employee Leave Object
2. Create Required Fields
3. Create Flow
4. Test Flow
5. Create Agent Action
6. Create Agent
7. Add Agent Instructions
8. Add Agent Action
9. Configure Permissions
10. Test Agent
11. Demo to Audience
12. Troubleshooting

---

# 1. Create Employee Leave Object

Navigate to

```
Setup
→ Object Manager
→ Create
→ Custom Object
```

| Property    | Value           |
| ----------- | --------------- |
| Label       | Employee Leave  |
| Plural      | Employee Leaves |
| Record Name | Leave Number    |
| Data Type   | Auto Number     |

Enable

* ✅ Allow Reports
* ✅ Allow Activities
* ✅ Track Field History

Click **Save**

---

# 2. Create Fields

Create the following fields.

| Field Label   | API Name         | Type      |
| ------------- | ---------------- | --------- |
| Employee Name | Employee_Name__c | Text      |
| Leave Type    | Leave_Type__c    | Picklist  |
| Start Date    | Start_Date__c    | Date      |
| End Date      | End_Date__c      | Date      |
| Reason        | Reason__c        | Long Text |
| Status        | Status__c        | Picklist  |

Status Picklist

* Pending
* Approved
* Rejected

---

# 3. Create Flow

```
Setup
→ Flows
→ New Flow
→ Autolaunched Flow (No Trigger)
```

Flow Name

```
Create Employee Leave From Agent
```

---

## Input Variables

| Variable     | Type | Input |
| ------------ | ---- | ----- |
| EmployeeName | Text | ✅     |
| LeaveType    | Text | ✅     |
| StartDate    | Date | ✅     |
| EndDate      | Date | ✅     |
| Reason       | Text | ✅     |

---

## Output Variables

| Variable       | Type | Output |
| -------------- | ---- | ------ |
| ResultMessage  | Text | ✅      |
| CreatedLeaveId | Text | ✅      |

---

## Create Records Element

Object

```
Employee Leave
```

Map

```
Employee_Name__c = {!EmployeeName}

Leave_Type__c = {!LeaveType}

Start_Date__c = {!StartDate}

End_Date__c = {!EndDate}

Reason__c = {!Reason}

Status__c = "Pending"
```

---

## Assignment

```
ResultMessage =
Leave Request Created Successfully

CreatedLeaveId =
Created Record Id
```

Save

Activate

---

# 4. Test Flow

Click **Debug**

Input

```
Employee Name

Venu

Leave Type

Casual

Start Date

Tomorrow

End Date

Tomorrow

Reason

Family Function
```

Expected

```
Flow Completed Successfully
```

Open Employee Leave

Verify

One record created.

---

# 5. Create Agent Action

Navigate

```
Setup

Agentforce Assets

Actions

New Action
```

Reference Type

```
Flow
```

Select

```
Create Employee Leave From Agent
```

Action Name

```
Create Employee Leave
```

Description

```
Creates a leave request for an employee.
```

For every input variable

Enable

```
Required
```

For output variable

Enable

```
Show in Conversation
```

Save

---

# 6. Create Agent

Navigate

```
Setup

Agentforce

Agents

New Agent
```

Name

```
HR Leave Assistant
```

Description

```
AI Assistant that helps employees apply leave.
```

Open Agent Builder

---

# 7. Agent Instructions

Paste

```
You are an HR Leave Assistant.

Help employees create leave requests.

Collect

Employee Name

Leave Type

Start Date

End Date

Reason

When all values are available

Invoke

Create Employee Leave

Confirm

Leave Request Created Successfully.

Be polite.

Keep answers short.
```

Save

---

# 8. Add Action

Inside Agent Builder

```
Actions

↓

Add Action

↓

Create Employee Leave
```

Save

Publish

---

# 9. Permissions

Give Agent User

Employee Leave Object

```
Read

Create

Edit
```

Field Permissions

Flow Access

Agent Action Access

---

# 10. Test Agent

Open Agent

Prompt

```
Apply casual leave tomorrow.

Employee Name is Venu.

Reason is Family Function.
```

Expected

Agent creates record.

---

# 11. Demo Script

## Demo Opening

"Today we are going to build a simple Leave Management application.

Normally this requires Java, Database, APIs and UI.

In Salesforce we will build it in minutes."

---

## Demo 1

Show

Employee Leave Object

Explain

```
Object = Database Table
```

---

## Demo 2

Show

Fields

Explain

```
No SQL

No DDL

Everything through clicks.
```

---

## Demo 3

Show

Flow

Explain

```
This is business automation.

No Java required.
```

---

## Demo 4

Show

Agent

Type

```
Hi

Apply casual leave tomorrow.

Reason Family Function.

Employee Name Venu.
```

Agent creates record.

---

## Demo 5

Open

Employee Leave

Refresh

Show new record.

Say

```
The AI did not type into the UI.

It understood my language,
called a Flow,
and created a Salesforce record.
```

---

# 12. Sample Prompts

Prompt 1

```
Apply casual leave tomorrow.

Employee Name Venu.

Reason Family Function.
```

Prompt 2

```
Apply sick leave from next Monday
to next Wednesday.

Employee Name Rahul.

Reason Fever.
```

Prompt 3

```
Create leave for Priya
for vacation
from July 10
to July 12.
```

---

# Demo Architecture

```
User

↓

Agentforce

↓

Agent Action

↓

Autolaunched Flow

↓

Employee Leave Object

↓

Salesforce Database

↓

Confirmation
```

---

# Demo Timeline

| Time    | Activity   |
| ------- | ---------- |
| 5 mins  | Object     |
| 5 mins  | Fields     |
| 10 mins | Flow       |
| 5 mins  | Test Flow  |
| 10 mins | Agent      |
| 10 mins | Agent Demo |
| 5 mins  | Questions  |

---

# Troubleshooting

## Flow not visible

* Activate Flow
* Must be Autolaunched

---

## Agent asks many questions

Improve Prompt Instructions

---

## Record not created

Check

* Object Permission
* Flow Permission
* Agent Action Permission

---

## Output missing

Enable

```
Show Output in Conversation
```

---

# Final Message

> Today we built an application, automated the business process, and enabled AI to work with it—all without writing Apex or Java. This is the power of Salesforce and Agentforce.

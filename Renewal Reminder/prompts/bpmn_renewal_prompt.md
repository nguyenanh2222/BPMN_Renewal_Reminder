# Prompt cho GitHub Copilot

Generate a BPMN 2.0 XML file for an Insurance Renewal Reminder process with 4 swimlanes: Customer, System, BA, Dev.

Requirements:
- Start Event: Contract renewal batch job runs every night
- Intermediate Timer Event: System checks PTD (paid-to-date) of policy, filters contracts with 15 days before renewal date effective
- Service Task: Check account balance for each policy, based on rest bill amount and policy type (regular paid / single paid). System chooses correct notify contact to send.
- Exclusive Gateway: Policy balance status?
  - If fully paid → Send Task: Renewal Notice (SMS/Email, color blue) → End Event
  - If premium missing → Send Task: Lapse Notice (SMS/Email, color red) → Customer lane: User Task "Go to Payment Gateway" → System lane: Service Task "Confirm Receipt" → Exclusive Gateway "Receipt Status?"
      - Full Receipt → End Event "Contract Active"
      - Partial Receipt → Service Task "Apply Tolerance/Loan Automate" → Gateway check → End "Active via Loan" or End "Lapsed"
      - No Receipt → Intermediate Timer Event "Tolerance Period" → End Event "Contract Lapsed"
  - If overpayment → Send Task: Billing Notice (SMS/Email, color purple) → End Event
- Sequence flows should be labeled clearly with branch conditions: `Paid fully`, `Premium missing`, `Overpayment`.
- BA lane: User Task "Define tolerance rules" and manage `NoticeTemplate` content for SMS/Email.
- Dev lane: Service Tasks "Implement loan automate logic" and "Implement notice template engine".
- Data Objects: Contract, ReceiptStatus, RiderList, ToleranceConfig, LoanPolicy, NoticeTemplate, NotificationConfig.
- Annotations: receiptRecorded flag, retryPolicy (3 attempts), idempotency note.
- One-time contract flow:
  - Start Event (One-time Payment)
  - BA User Task: Configure Notification Schedule
  - Dev Task: Deploy Scheduler / set cron
  - System Timer Event: Scheduled trigger
  - Service Task: Prepare Notification Content
  - Send Task: Notify One-time (SMS/Email)
  - End Event
- Data Objects: Contract, PaymentStatus, RiderList, NotificationConfig.
- Annotation: notification_sent flag (boolean), retryPolicy (3 attempts), idempotency note.
- Use BPMNDiagram layout with larger lanes and task icon-friendly shapes so the model looks correct in Camunda web.

Output:
- Valid BPMN 2.0 XML with proper namespaces
- Include bpmndi:BPMNDiagram with coordinates so layout is preserved
- Use clear IDs and names for each element

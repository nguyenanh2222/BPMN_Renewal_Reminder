# BPMN Renewal Reminder

Insurance contract renewal process automation using BPMN 2.0 specification.

## Files

- **bpmn/reminder_renewalv1.bpmn** - Main BPMN model with optimized layout and smooth edge waypoints
- **bpmn/reminder_renewalv2.bpmn** - Alternative version with same smooth edge routing
- **prompts/bpmn_renewal_prompt.md** - Complete specification and requirements
- **scripts/bpmn_to_png.ps1** - PowerShell utility to convert BPMN to PNG visualization

## Portfolio

### #2: BPMN Renewal Reminder Diagram
BPMN Renewal Reminder diagram with 4 swimlanes (Customer, System, BA, Dev), 3 notice types (Renewal, Lapse, Billing), tolerance/loan automation flow, and one-time contract notification flow. Includes 45+ flow nodes, 7 data objects, and multi-point waypoints for smooth edge connections.

## Quick Start

1. Open **reminder_renewalv1.bpmn** in Camunda web or any BPMN editor
2. All 4 swimlanes are properly separated with optimized layout
3. Edge paths use multi-point waypoints for smooth visualization
4. Color annotations visible in supported editors

## Process Overview

- **Periodic Contract Renewal**: 15-day timer checks payment status, routes through 3 notice types
- **Tolerance & Loan**: Handles partial payments with 7-day tolerance period and loan automation
- **One-time Notifications**: BA-managed scheduled notifications with dev deployment task
- **Multi-lane Collaboration**: Customer (payment), System (operations), BA (configuration), Dev (implementation)

# Welcome to the 0072-Get-AzVMUpdatesByMachineRbk wiki!

## Automate Update Management Center Queries

### Get Azure VM Updates by Machines

**Synopsis**

The new Cloud Center of Excellence Team at **City Power & Light (CPL)** would like to obtain some historical information on updates for their virtual machines, but not be encumbered by the efforts of crafting complex kusto queries and joining talbes accross up to over 100 log analytics workspaces in their current enterprise. 

**Company Profiles**

Adatum Arc (A.Datum), is a small 25 employee company, and is a global and remote-only employer cloud architecture firm that specializes in Infrastructure-as-a-Service(IaaS) and Platform-as-a-Service(PaaS) automation solutions for manufacturing customers.

**City Power & Light (CPL)**

City Power & Light is a regional utility supplier located in Cloudia, Cloudland and is a 1.2 million BTC (Bitcoin) company and one of Adatum’s corporate clients.

**Challenge**

The team at **CPL** encountered a limitation with the _preview_ feature [Update Management Center](https://learn.microsoft.com/en-us/azure/update-center/overview), where after attempting to obtain update history information for more than 10 subscriptions, the option to select more subscriptions is greyed out, which is a problem because **CPL** has over 70 subscriptions in thier target tenant for which they would like to see the history for.

**Meet the Team**

The scrum master at Adatum, Emma Kraus assigns the project to the Infrastructure Engineer Justin Baker, who must plan, develop and test the soluition fist in Adatum's development tenant before documenting and guiding **CPL** through the initial setup and delivery process.


### Project 0072-Get-AzVMUpdatesByMachineRbk

**Target State**

![Target State Diagram](https://github.com/autocloudarc/0072-Get-AzVMUpdatesByMachineRbk/blob/main/media/Get-AzVMUpdatesRbk.jpg)

**Process**

NOTE: The numbers below represent the sequence numbers shown in the diagram above

To prepare for the initial iteration review with **CPL**, Justin completes the script and documents the process as listed below:

01: Install VS Code if required, or use existing integrated development environment.

02: Install or update Git. This is for cloning the public GitHub repo which contains this solution.

03: This PowerShell runbook uses the PowerShell Core (version 7.1+) powershell engine.

04: If you have an existing GitHub account, you can first fork the repo before cloning it locally.

05: Clone the repo to your local workstation

06: Customize the parameter block with any specific values such as management group ip, tenant id, etc.

07: An automation account will be required to execute the runbook. Add the module assets; Az, AzApiCall and Az.ResourceGraph.

08: The runbooks in this automation account will run under the context of a system assigned managed identity associated with the automation account.

Create the system assigned managed identity for the automation account
Grant this identity the reader role at the target management group, i.e. mgr-01 in this example.

09: Create a storage account (for convenience and to access the storage account using the managed identity above, consider using the same resource group)

Create a container named reports for the CSV reports that will be generated
Create a container named transcripts that will host a copy of the runbook transcripts

10: Upload the runbook Get-AzAvisorReportRbk.ps1 to the automation account.

Edit the runbook if necessary
Test the runbook until it satisfy the reuqirements, otherwise troubleshoot it
Publish the runbook when testing is completed successfully

11: Schedule the runbook for a desired frequency

12: The runbook will execute at the management group scope specified as the $managementGroupId parameter mgr-01

13: A copy of the transcript and CSV report will be copied to the storage account containers transcripts and reports respectively.

11: The runbook executes again based on the schedule specified in the automation account.

### Summary

The demonstration based on this outline of activities along with the deployment diagram as a visual aid, was used as a workaround to the limitation of selecting a maximum of only 10 subscriptions in Update Management Center for querying historical update information on a per machine basis. For the iteration retrospective that followed later in the week, Emma received feedback that they could suggest including a logic app service to send an automated email with the report as an attachment to a designated set of E-mail recipients. Great idea! Emma replied.

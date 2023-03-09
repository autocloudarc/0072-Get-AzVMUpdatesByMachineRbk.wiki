# Welcome to the 0072-Get-AzVMUpdatesByMachineRbk wiki!

## Automate Update Management Center Queries

### Get Azure VM Updates by Machines

**Synopsis**

The new Cloud Center of Excellence Team at **City Power & Light (CPL)** would like to obtain some historical information on updates for their virtual machines, but not be encumbered by the efforts of crafting complex kusto queries and joining talbes accross up to over 100 log analytics workspaces in their current enterprise. 

**Company Profiles**

Adatum
Adatum Arc (A.Datum), is a small 25 employee company, and is a global and remote-only employer cloud architecture firm that specializes in Infrastructure-as-a-Service(IaaS) and Platform-as-a-Service(PaaS) automation solutions for manufacturing customers.

**City Power & Light (CPL)**
City Power & Light is a regional utility supplier located in Cloudia, Azureland and is a 1.2 million BTC (Bitcoin) company and one of Adatum’s corporate clients.

**Challenge**
The team at Fabrikam have been exporting advisor results manually from the portal, but these must be generated for each subscription and since they have such a large volume of subscriptions, which is over 100, mostly categorized by applications and environments, this activity has proved too cumbersome to even attempt with this approach. encountered a limitation with the _preview_ feature [Update Management Center](https://learn.microsoft.com/en-us/azure/update-center/overview), where after attempting to obtain update history information for more than 10 subscriptions, the option to select more subscriptions are greyed out, which is a problem because **CPL** has over 70 subscriptions in thier target tenant for which they would like to see the history for.

The Team at **CPL** is unable to query update history information for more than 10 subscriptions at a time because after that many, the option is greyed out to select more subscriptoins from the Update Management Center interface. 

**Meet the Team**
The scrum master Emma Kraus assigns the project to her DevOps Engineer Akiko Ishikawa, who must plan, develop and test the soluition fist in Adatum's development tenant before documenting and guiding the Fabrikam through the initial setup and delivery process.


### Project 0072-Get-AzVMUpdatesByMachineRbk

**Target State**


Process
NOTE: The numbers below represent the sequence numbers shown in the diagram above

To prepare for the initial iteration review with Fabrikam, Akiko completes the script and documents the process as listed below:

01: Install VS Code if required, or use existing integrated development environment.

02: Install or update Git. This is for cloning the public GitHub repo which contains this solution.

03: This PowerShell runbook uses the PowerShell Core (version 7+) powershell engine.

04: If you have an existing GitHub account, you can first fork the repo before cloning it locally.

05: Clone the repo to your local workstation

06: Customize the parameter block with any specific values such as subscription name, or tenant id, etc.

07: An automation account will be required to execute the runbook. Add the module assets; Az and AzApiCall.

08: The runbooks in this automation account will run under the context of a system assigned managed identity

Create the system assigned managed identity for the automation account
Grant this identity the reader role at the target management group, i.e. mgr-01 in this example.

09: Create a storage account (for convenience, consider using the same resource group)

Create a container named reports for the CSV reports that will be generated
Create a container named transcripts that will host a copy of the runbook transcripts

10: Create a logic app with the following actions

When a blob is added or modified (check using an hourly schedule)
Get the blob content
Send an email (to a specified recipient) with the blob content as an attachment

11: Upload the runbook Get-AzAvisorReportRbk.ps1 to the automation account.

Edit the runbook if necessary
Test the runbook until it satisfy the reuqirements, otherwise troubleshoot it
Publish the runbook when testing is completed successfully

12: Schedule the runbook for a desired frequency

13: The runbook will execute at the management group scope specified as the $managementGroupId parameter mgr-01

14: A copy of the transcript and CSV report will be copied to the storage account containers transcripts and reports respectively.

15: An email will be sent to the designated recipient specified in the logic app action with the latest report attached.

12: The runbook executes again based on the schedule specified in the automation account.

### Summary
The demonstration based on this outline of activities along with the deployment diagram as a visual aid, was effective in convincing the Fabrikam Cloud Solutions Architect, Ito to make follow up arrangements with the Adatum Client Success Manager Nicole Thomas. Nicole asked Akiko to schedule some time later in the week to guide Fabrika through the deployment. During the iteration retrospective that followed, Emma solicited feedback from the team to assess the success of the sprint as well as opportunities for improvement. This was done to also anticipate future potential features they can continue to offer for Fabrikam to make implementing the solution even easier and more streamlined.

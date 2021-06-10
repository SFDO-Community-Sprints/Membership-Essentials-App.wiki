# Current Functionality

### Membership Dates & Status
[What does the package currently do]?

### Membership Contact Roles
[What does the package currently do]?

## Setup Steps
* New scratch org: assign the Manage Memberships permission set
* Automated reminder users will need to add a org-wide email address, specific that address for the Automated Process User in Automation settings, and schedule the Flow

# Configuration & Technical

**Data Model**

The Membership Schema uses a mix of Standard, NPSP, and Custom objects. It has been designed so that NPSP is not a dependency - you can use this model on its own.

Behold: [Object Model](https://drive.google.com/file/d/1zu1199WF7od-WmdEsRz2L1fSsu5cxvqJ/view)

**Custom Objects**
* Membership: This is the main object in the model and represents the membership for this account and/or contact. 
* Membership Contact Role: This is similar to an Opportunity Contact Role and connects contacts to the membership. One membership may have many membership contact roles.

**Automation/Code**
* Contact Trigger:
* Trigger Handler Class: Starting point to handle complex logic set into a trigger.
* ConfigurationService Class:
* Contact Handler Class: 
* MembershipContactRoleService Class: 
* Flow

**Other Configuration**
* Permission Set: "Manage Memberships" - will need to assign when creating a new scratch org to access previous work

**Data Dictionary**
This [working document](https://docs.google.com/spreadsheets/d/1B1I9xvZy-TzkVSjIY2hMOYKR_Nkt3lSLpYklFZbz8ys/edit#gid=0) shows existing fields in the package.

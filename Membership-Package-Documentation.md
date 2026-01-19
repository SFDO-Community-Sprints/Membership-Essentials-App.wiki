# Current Functionality

### Membership Form Submission
[What does the package currently do]?

### Membership Contact Roles
[What does the package currently do]?

### Membership Dates & Status
[What does the package currently do]?

# Package Documentation for End Users (work in progress - last updated in March 2025)
* [Membership Essentials App - Package Documentation](https://sfdo-community-sprints.github.io/Membership-Essentials-Documentation)

# Sprint Testing Org Setup

## Setup Steps

### Using Metecho:
* Log in to Metecho using your GitHub login: https://metecho.herokuapp.com/login
* Find the Membership Schema and Benefits project: https://metecho.herokuapp.com/projects/membership-schema-and-benefits
* Click into the Epic for this Sprint and either
    * Click on Create a Scratch Org below the progress bar under "My Epic Scratch Org" OR
    * Click on the task you are assigned to
        * Click on Create a Scratch Org for the task
Note:
* If installing for your organization, be sure to test in a sandbox first
* Note that NPSP will be required to take advantage of the NPSP Payment object, General Accounting Units, GAU Allocations, etc.
* Resource - [AppExchange Basics](https://trailhead.salesforce.com/content/learn/modules/appexchange_basics)

### Automated Testing Setup
* Some testing setup steps are set up automatically when creating a scratch org in our Metecho epics after July 2025

### Verify Permission Set Assignment
* Verify that the Memberships: Manage permission set has been assigned to your user (User User): (Setup > Permission Sets)
* Resource: [Assign Permission Sets to a Single User | Salesforce Security Guide](https://developer.salesforce.com/docs/atlas.en-us.securityImplGuide.meta/securityImplGuide/perm_sets_assigning.htm)

### Verify Package Related Flow Activation
* Verify that all BPEV & DPEV flows, and the Membership Form Submission - AFTER - MFS auditor are active.
    * The Create Opportunity Create DPEV and the Opportunity Line Item - After - Membership flows are currently a work in progress and are on the roadmap for testing during the January 2026 sprint.

### Verify Compact Layout Assignment
* Verify that the compact layout "Compact Product Layout for Memberships" has been assigned to the system administrator profile on the Product object

### Assign Page Layouts
* Product object: Product Layout for Memberships as default for the system administrator
* Account object: Account Layout for Memberships as default for the system administrator
* Contact object: Contact Layout for Memberships as default for the system administrator

### Products Setup
* Update all products to the Product Family "Membership"
* Add each product to the Standard price book and activate it
* Optional: Create additional products to set up upgrade/downgrade path and different membership term lengths testing
    * Ensure the SKU field is populated
    * Sample Product Names:
    > * Individual Membership
    > * Dual Membership
    > * Family Membership
    > * Corporate Business Partner
    * Monthly, quarterly, or lifetime memberships
* Resources:
    * [Set up Products](https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/create-customize-products) (App Launcher > Products)
    * [Set Up Price Books](https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/create-custom-price-books) (App Launcher > Price Books)
    * Resource: [Add products to price books](https://help.salesforce.com/s/articleView?id=sf.comm_products_pricebooks.htm&type=5)
    * [Create Custom Price Books Unit | Salesforce Trailhead](https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/create-custom-price-books)
    * Salesforce Help Article: [Create Custom Price Books](https://help.salesforce.com/s/articleView?id=sf.pricebooks_create.htm&type=5)

### Optional Testing Setup
* Move the Memberships app to the top of the app launcher
* For each object in the Memberships app, pin the All list views

## Getting Started
* Start by adding standard membership(s) to Products. Custom fields available for membership Products include Renewal Option, Term, Term Unit, Grace Period (Days), Downgrade Path, and Upgrade Path. _(NOTE: A Product type for memberships has not been added at this time since Products cannot be deleted, only archived. Therefore, if a Product with a Membership Type was archived, this would prevent the org from being able to remove the managed package in the future. Alternatively, users can add Membership as a Product type themselves if they would like a different Page Layout for Membership Type Products.)_

# Configuration & Technical

**Data Model**

The Membership Schema uses a mix of Standard and Custom objects. It has been designed so that NPSP is not a dependency - you can use this model on its own. NPSP can be incorporated to make use of the Payment object along with the General Accounting Unit and GAU Allocation objects.

Behold: [Object Model](https://drive.google.com/file/d/1zu1199WF7od-WmdEsRz2L1fSsu5cxvqJ/view)

**Custom Objects**
* Membership: This is the main object in the model and represents the membership for this account and/or contact. 
* Membership Contact Role: This is similar to an Opportunity Contact Role and connects contacts to the membership. One membership may have many membership contact roles (e.g. family members).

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
This [working document](https://docs.google.com/spreadsheets/d/1B1I9xvZy-TzkVSjIY2hMOYKR_Nkt3lSLpYklFZbz8ys/edit#gid=0) shows existing fields in the package. The data dictionary was updated during the March 2023 Community Sprint.

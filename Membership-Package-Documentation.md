# Package Documentation for End Users (work in progress - last updated in March 2025)
* [Membership Essentials App - Package Documentation](https://sfdo-community-sprints.github.io/Membership-Essentials-Documentation)

# Current Functionality

### Membership Form Submission
[What does the package currently do]?

### Membership Contact Roles
[What does the package currently do]?

### Membership Dates & Status
[What does the package currently do]?

# Sprint Testing Org Setup

## Setup Steps

### Using Metecho:
* Log in to Metecho using your GitHub login: https://metecho.herokuapp.com/login
* Find the Membership Schema and Benefits project: https://metecho.herokuapp.com/projects/membership-schema-and-benefits
* Click into the Epic for this Sprint and either
1.	Click on Create a Scratch Org below the progress bar under "My Epic Scratch Org" OR
2.	Click on the task you are assigned to
2.1.	Click on Create a Scratch Org for the task

    * If installing for your organization, be sure to test in a sandbox first
    * Note that NPSP will be required to take advantage of the NPSP Payment object, General Accounting Units, GAU Allocations, etc.
    * Resource - [AppExchange Basics](https://trailhead.salesforce.com/content/learn/modules/appexchange_basics)

### Assign Permission Set
* Assign the Memberships: Manage permission set (Setup > Permission Sets)
* Resource: [Assign Permission Sets to a Single User | Salesforce Security Guide](https://developer.salesforce.com/docs/atlas.en-us.securityImplGuide.meta/securityImplGuide/perm_sets_assigning.htm)

### Org-Wide Email Address
* Create an Organization-Wide Email address (Setup > Organization Wide Addresses)
* Resource: [Setup an Organization-Wide Email Address](https://help.salesforce.com/s/articleView?id=sf.emergency_response_admin_email_address.htm&type=5)

### Update Process Automation Settings
* Set the “Automated Process User Email Address” to reflect your newly created Organization-Wide Email address in the step above (Setup > Process Automation Settings)
* Resource: [Emails from the Automated Process User](https://help.salesforce.com/s/articleView?id=release-notes.rn_forcecom_flow_set_from_email_address_for_automated_process_user.htm&release=226&type=5)

### (Placeholder - Flow Schedule Update(s))
* Navigate to Setup > Flows and update the schedule for the flow called X
* Resource: [Schedule-Triggered Flow Considerations](https://help.salesforce.com/s/articleView?id=sf.flow_considerations_trigger_schedule.htm&type=5)

### Customize Product Object
* Add custom fields to the Product page layout where desired: “Custom fields available for membership Products include Renewal Option, Term, Term Unit, Grace Period (Days), Downgrade Path, and Upgrade Path.”
* Resource: [Customizing Page Layouts](https://help.salesforce.com/s/articleView?id=sf.customize_layoutcustomize_pd.htm&type=5)
* Add Product Family picklist values if desired/needed
* Resource: [Manage Picklist Values](https://trailhead.salesforce.com/content/learn/modules/picklist_admin/picklist_admin_manage)

### [Set up Products](https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/create-customize-products) (App Launcher > Products) for memberships
* Sample Product Names:
> * Individual Membership
> * Dual Membership
> * Family Membership
> * Corporate Business Partner
* You may add additional fields to the Product object if you need to track additional information about the product itself (e.g. max number of members or number of membership cards to print)

### [Set Up Price Books](https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/create-custom-price-books) (App Launcher > Price Books) for your overarching Membership Program
* Resource: [Create Custom Price Books Unit | Salesforce Trailhead](https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/create-custom-price-books)
* Salesforce Help Article: [Create Custom Price Books](https://help.salesforce.com/s/articleView?id=sf.pricebooks_create.htm&type=5)

### Add Products to Price Books
* Go back to the Product object and add the product(s) to the appropriate price book(s) for each membership related product.
* Resource: [Add products to price books](https://help.salesforce.com/s/articleView?id=sf.comm_products_pricebooks.htm&type=5)

### Optional
* Go to Setup > Object Manager > Membership Contact Role and add values to the Type picklist if desired/needed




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

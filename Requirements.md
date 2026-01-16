We've reviewed the list of requirements and confirmed that the model fits. Notes below

## **Membership**

* Track memberships or distinct types of memberships
    * The "Membership" object can encompass memberships as well as sponsorships (corporate memberships), provides a high-level overview of allocated benefits and usage of those benefits.
    * Record Types could be used to define sponsorships, benefits, and other specific distinctions.
    * Ability to create different types of membership (Individual and Business) with different requirements for each level ($500 may qualify for Individual Gold Membership or a Silver Membership for a business membership).
* Ability to declaratively set start/end dates (one year vs. calendar year vs. specific dates throughout the year i.e. quarterly - Do they get more or fewer days?).
    * Monthly, quarterly, or annual renewals
* Ability to easily extend/renew memberships
    * Through automated email reminder to member?
* Automate renewal period (set logic for whether an overlapping membership extends/renews or is counted as an additional gift/non-membership)
    * Payments received X days before end date and X days after end date = Renewal
    * Grace period - New membership or extension?
* Track retention, renewal, and reacquisition
    * Custom fields for dates and statuses on a custom object
    * Automate labeling of membership opportunities as new, renewal, reacquisition (could be a future iteration)
* Automated renewal reminders (X days before) - Sends email
    * Different settings (On/Off & X Days) based on Type?
    * Send email notification when the membership has expired (to member, staff, or both). Potentially inform of grace period when they can still renew/reactivate.
* Individual memberships
    * Tracked w/ Membership object + Membership Contact Role junction object
* Dual & Household memberships
    * Supported using one Membership object and a Membership Contact Role object for each member or recipient
* Organizational memberships
    * Multiple contacts attached to a membership, not necessarily tied to the same account from opportunity or membership
    * Supported via Membership Contact Role
    * Membership can be assigned to specific or additional contacts - relevant for organizational memberships that grants membership to a specific number of members
    * Supported because Memberships doesn't flow down to contacts via account; Affiliations could be leveraged to automate if desired.
* Memberships without payment, e.g. gift memberships & subscriptions
    * Benefit does not need to be linked to an opportunity
    * Free memberships
* Gifted Memberships
    * Someone pays for some someone else's membership (sponsorship or Pay It Forward model)
    * Anonymous gift memberships (email notification suppression?)
* Allow a member to upgrade their membership or obtain a renewal in advance of expiration
    * Prorated amounts
    * Handling partial membership time period
* Easily allow internal Salesforce users to create membership orders from an opportunity or create memberships directly
* Option for membership approval
    * Foster care scenario - may need to ensure someone can't auto-access
    * Alumni scenario - Is a person actually an alum?
    * Banned scenario - Was someone prohibited from becoming a member?
* Membership levels & products
    * Retains current flexibility to use either a membership picklist on Membership (rather than opportunity) or use various record types or products to track this.
* Keep track of multiple memberships assigned to a single contact
    * Could have multiple active memberships
* Personal Membership/Non-tax deductible amount
    * Flexibility to use either opportunity or opportunity product for this
* Acknowledgements & Receipting
    * Payment acknowledgement/receipting continues to be handled on the opportunity
* Membership card or other notifications
    * Optional business process
    * Emails could be created or automated based on the Membership object attributes
    * Bar code and/or [QR code?!](https://sfdctechie.wordpress.com/2017/09/02/generate-qr-code-for-any-salesforce-object/#:~:text=Fill%20field%20name%20with%20%E2%80%9CQR)
    * VF to print off cards
    * Is it valid or expired?
* Automate renewal creation and reminders
    * Optional, based on business processes (could automate this in many ways internally); Not part of the initial package (MVP).
    * Automate renewal reminder emails
* Marking memberships as lapsed
    * End date field on Membership object
* Grace period
    * Defined by business process/future requirement
    * Could be ___ Days
    * See periodic/recurring payments requirement below
* Multi-year/quarterly/monthly memberships
    * Defined by business process/future requirement
* Membership # associated with Contact(s)
    * Optional business process, could live on Membership Contact Role, contact, account, or custom object
* Suspending / Cancelling memberships
    * Could suspend either at Membership level (using picklist or setting the end date) or at Membership Contact Role
    * Could automate using affiliation status for business (if organization member has organization membership and then leaves organization)
* Periodic/recurring payments for memberships
    * Payments are separate from memberships
    * Can be handled on opportunity with payments, or even recurring donations (utilizing NPSP)
Suspension of membership if recurring payment missed (Optional; could be automated/future)
* **Won't** Limit one membership per household (after subsequent discussions multiple memberships will be allowed per household)
    * Accidentally purchase multiple memberships
    * What happens when a second transaction comes up?
* Standard reporting
    * All members, active members, expired members
    * Overlapping memberships
    * Memberships without contact roles (already an Issue)
* Communities compatibility/automation
    * Supports all licenses
    * Membership records are decoupled from Sales Cloud object
    * Deactivate community user if their membership expires/terminates/lapses
* Webform/Application form for someone becoming a member
    * Decide which fields should be on the membership application
    * Generates web form which can be embedded on website (Like Volunteer Management Module)
* Customization guide/great documentation/suggestions/recipes for common customizations or various data models

## **Benefits**

* Overlapping membership levels, especially re: discounted levels like senior or student
    * This is a business process decision to be made by the organization; could assign additional benefit items based on org business process. Example: Senior + student discount; can be assigned additional benefits item; Benefits object could have a senior/student level picklist or simply choose one over the other, could use discounting in opportunity products.
* Tying benefits to specific events, e.g. seats, ads
    * Have flexibility to connect
    * Could create a lookup relationship from benefit to campaign
    * Membership comes with 10 course discounts per year. Wanted to keep track the total discounts used.
* Differentiate between membership benefit entitlements and actual receipt of benefits
    * Optional "benefits use" object could be built or simply use picklist on benefit item
* Track if member declines benefits - relates to tax-deductibility as well
    * Could be supported according to business processes
* Benefits over longer period of time, including over multiple events
    * Supported
* Benefit/purchase rollovers - Yes, could be moved to another benefits object
    * Status in benefit Assignment - Yes, could be picklist or additional object
* Different benefits -> New vs. renewing
    * Business process decision
* Option for Donations from Donor Advised Funds (DAFs) to be contributed to donor but not calculated towards membership
    * DAFs are ineligible for benefits

## **Requirements to Refine**
BDI considerations

![Image of Philly member poster notes](https://user-images.githubusercontent.com/385234/199785067-e1577736-6574-4061-9143-63cdf853e6aa.jpg)
Image of MemberPosterPhoto.jpg

## **Ongoing concerns**
* Complexity of the model
    * LDV performance issues
    * End-user friendliness
    * Distance between contact and benefits
* Rollups
* *How does a member renew?
# Project Team
Chris Pifer, Jillian Niler, Amanda Styles, Duncan McGovern, Rachel Whaley, Brandon Mead, Emily Wilson, Michael Beaty, Rex Clark

## Discussion 2/10
* Review of the current schema
* Discussion of CDM and how this plays in
* Reliance (or not) on Products?
* **Additional "Membership Type" object vs using a picklist & custom settings or similar to control logic**
    * This is a big sticking point before deciding how to automate things like dates
    * Talked long and hard about this; want to keep it as a custom setting in order to make deployments etc easy
* Auto-creating Memberships from Opportunities
    * Assumption that external systems will be creating Opportunities, would like to automate creating memberships for these
    * Possible wizard NPSP-settings style for mapping business logic
* Lookup on Contact to most current membership (same idea as Levels) - ability to include/exclude based on some criteria

### Documentation
* Some confusion re: where to find past documents and documentation
* Added a [Data Dictionary](https://docs.google.com/spreadsheets/d/1B1I9xvZy-TzkVSjIY2hMOYKR_Nkt3lSLpYklFZbz8ys/edit#gid=0)

## Day 2
* Targeting a roll-out some configuration/automation to mimic existing NPSP features (date & status rollups)
* Challenges of managing up/downgrades & reporting on this
    * Paying for an upgrade
        * Opportunity
    * Gift membership, complimentary membership
    * How do Opportunities fit into this?
        * Lookup could go from Membership to Opportunity (purchase personal & gift memberships) OR vice-versa (one Membership record remains over time with annual payments - Opportunities - made over time)
* Importance of being able to report on one person/account with multiple concurrent memberships types
* Importance of separating financial (Opps) from membership details
* Some organization might want to create a new Membership record each year (easily report on members in a given year); others might prefer a single Membership record (preserve a membership number) where multiple Opportunities (or Opportunity Products) look up to it (child transactions)
* Some organizations auto-create memberships based on donations; others do not; some remove membership dues from donations reporting
* NPSP pain points - automation around amounts, levels, dates; reporting on fundraising campaigns - how many successful upgrades?

### 3 Models
It will be important to provide a recommendation for orgs that use this package, but allow flexibility

1. Every membership-related transaction creates a new membership record
    * No $0 Opportunities
    * External integration/batch entry won't need automation to find existing Membership
    * Closest match to existing NPSP model
2. 
3. Only ever have one Membership record per type of membership


## Wishlist items
* Ability to declaratively set start/end dates (one year vs calendar year vs specific dates throughout the year i.e., quarterly - do they get more or fewer days?)
* Members of a household (automatically add all account contacts for some types of memberships)
    * One person vs couple vs whole family
* Automated renewal reminders (how many days before) - sends email
* Ability to easily extend/renew membership
* Different levels of membership
* Set logic for whether an overlapping membership extends/renews or is counted as an extra gift/non-membership
# Rapid POS AmmoReady Integration Release Notes  
Release Date: December 2, 2026
 
---
 
## Overview  
This release includes several bug fixes and enhancements improving AmmoReady order processing, synchronization, connector performance, security, and configuration options.
 
---
 
## New Features & Enhancements  

### Edit Orders in Counterpoint When Marked Ready for Pickup  
Orders marked as Ready for Pickup in AmmoReady can now be edited in Counterpoint.  
- Previously, the only option available was Mark as Fulfilled when fulfilling the order in Counterpoint.
- Moving forward, marking an order as Ready for Pickup or Mark as Fulfilled in AmmmoReady will allow the order to be edited/processed in Counterpoint.
 
### Dedicated SQL Login for the Connector  
The connector now connects to the Counterpoint database with its own dedicated SQL Login, instead of sharing the main SQL Login used by Counterpoint. Because the connector's database activity can now be identified separately from Counterpoint's, Rapid can limit how much of the SQL Server's CPU the connector uses, so that connector activity does not slow down Counterpoint for store users.  
- The SQL Login is created automatically during the connector upgrade.  
- The new login receives the same server and database permissions as the existing Counterpoint SQL Login, so the connector continues to work the same way as before.  
- A unique, strong password is generated for the login and is stored only in encrypted form in the connector's configuration. A new password is generated each time the connector is upgraded.  
- Do not change the password for this SQL Login or remove the login. The connector depends on it, and its password is managed automatically by the upgrade process.
 
### Updated Functionality for Run AmmoReady Connector (Manually) via Menu Button  
- Updated the Run AmmoReady Connector menu button to use an internal, stored procedure–driven execution model instead of invoking an external executable.  
  - This allows users who have access to the menu button to manually run the connector from any station. Previously, manually running the connector was only reliable when initiated directly from the server.  
- Introduced a Manual Run Connector action flag within the AmmoReady configuration.  
  - The flag is stored in the configuration table and is set when the Run AmmoReady Connector menu button is clicked.  
  - This flag functions as a one-time action control and remains enabled until it is processed by the connector.  
- Added background processing logic to execute the connector based on the action flag.  
  - A scheduled process, driven by a CRON-based schedule stored in the configuration table, checks for the Manual Run Connector flag at regular intervals.  
  - The Manual Run Connector Execution Time CRON schedule is configurable from the AmmoReady Configuration screen.  
  - If the AmmoReady connector is not currently running, it will execute for all configured accounts based on the CRON schedule (typically within one minute), and the action flag will be automatically cleared when execution begins.  
  - If the connector is already running, the system waits for the current execution to complete, then restarts the connector (typically within one minute) for all configured accounts and clears the action flag.
  - This ensures connector executions do not overlap while still allowing users to safely trigger a manual run.

### Mark All Messages as Read  
Added a "Mark All Messages as Read" option for AmmoReady messages.  
- Instantly marks all messages for that connector/user combination as read, stopping repeated pop-up notifications.  
- Useful after repeated error messages from a temporary internet outage, or other high-volume alerts that have already been reviewed.  
- Messages are not deleted. All connector messages remain accessible in Counterpoint and can be reviewed at any time.  
- Available from Connectors > AmmoReady > Configuration & Mapping > Mark All AmmoReady Messages as Read.
  
### New AmmoReady Connector Configuration Options  
Added new AmmoReady Connector configuration options for improved performance and troubleshooting.  
- **Mark Alerts as Read in Message Center After Days:** Automatically marks connector alerts as read after a defined number of days, reducing repeated Message Center pop-up notifications.  
  - The default value is 3 days.  
  - Messages older than the configured number of days are marked as read for all users, keeping recent alerts visible while preventing older messages from repeatedly appearing as pop-ups when logging into Counterpoint.  
  - To manually mark more recent messages as read, use Mark All AmmoReady Messages as Read.  
- **Windows Service configuration fields:** Added for improved troubleshooting.  
- **Log Max Files to Keep and Log Max File Size:** Added for improved troubleshooting.  
  - By default, the connector retains 9 log files, each up to 10 MB in size.  
  - A new log file is created each day.  
  - This typically provides sufficient historical data for troubleshooting without consuming excessive server storage. If extended log history is required, these settings can be adjusted by Rapid programmers.
    
### Configurable Inventory Transfer Between Locations  
Added a configuration option, Enable Inv. Transfer, to control whether a Transfer Out is automatically created when an AmmoReady order is downloaded for an item that no longer has available quantity at the selling location.  
- This option is OFF by default.  
- Example scenario:  
  1. Item has a Qty Available of 1.  
  2. Item is sold on AmmoReady.  
  3. Before the AmmoReady order is downloaded, the item is sold on a different ticket in store. Qty Available is now 0.  
  4. The AmmoReady order is downloaded into Counterpoint. Qty Available is now -1.  
- When the option is ON and another location has inventory, a Transfer Out is created and saved. The user then adds the serial number and posts the Transfer Out, and posts the corresponding Transfer In.  
- When the option is OFF, no Transfer Out is created.
    
### DOB Validation Limited to Firearm and NFA Purchases  
Date of Birth is now validated only for AmmoReady customers purchasing firearms and NFA items.  
- Previously, DOB was validated for all AmmoReady customers, regardless of the items purchased.
  
### Cancelled Orders No Longer Downloaded into Counterpoint  
Cancelled AmmoReady orders are no longer pulled into Counterpoint.  
- If an AmmoReady order is cancelled before the AmmoReady connector sync runs, the order will not download into Counterpoint.  
- If an AmmoReady order is cancelled after the AmmoReady connector sync runs, the order will show in Counterpoint.  
Note: Orders cancelled after the sync has run must be cancelled/refunded in both Counterpoint and AmmoReady.
 
---
 
## Bug Fixes  

### Order Download Fix for Field Length Limits  
Fixed an issue where some AmmoReady orders did not download into Counterpoint.  
- Previously, if the AmmoReady data for the Name, Phone 1, Email, Address 1, Address 2, or Zip Code fields exceeded the Counterpoint field length, the order did not download into Counterpoint.  
- These fields are now truncated to the Counterpoint field length so the order downloads, consistent with the existing behavior for other fields.
 
### Charge Sales Tax Sync Fix  
Fixed an issue where the Charge Sales Tax setting for items in Counterpoint was not updating in AmmoReady.  
- Previously, an item remained Taxable in AmmoReady even after it was set to not taxable in Counterpoint.  
- The Charge Sales Tax setting now syncs correctly to AmmoReady.
  
### Local Inventory Item Creation Fix  
Fixed an issue where the integration could not create an item on AmmoReady when the item's UPC did not exist on the distributor.  
- Previously, the Override Price and Override Description checkboxes added in a prior release caused item creation to fail for items whose UPC was not found on the distributor.  
- Items are now created on AmmoReady regardless of whether they are distributor items or local inventory items.
  
### Cancelled Order Double Payment Fix  
Fixed an issue where a cancelled order was coming into Counterpoint with the order total doubled.  
- Previously, an order with a total of $100 would show $200 when cancelled.  
- Cancelled orders now reflect the correct order total.
  
### Configuration Form Checkbox Descriptions Fix  
Fixed the configuration form so checkbox descriptions are fully visible.
 
### Ship To Name Mapping Fix  
Updated the Ship To mapping to check for Business Name first, then License Name on AmmoReady.  
- Previously, only Business Name was checked. If Business Name was blank, the Ship To Name was left blank.

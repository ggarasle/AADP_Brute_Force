# Azure Active Directory Powershell Brute Force Blocking

### This script will do the following

- Search for all login attempts from the application "Azure Active Directory Powershell"
- Extract every Unique IP address entry
- Compare the IP addresses to confirm it is not one of our Trusted IP's
- Confirm if a Named location exists called "AAD Powershell Brute Force IP's"
  - If it doesn't exist it will create one
- Verify if an entry already exists for the IP address
  - If it doesn't exist it will create one
- Check for a Conditional Access Policy called "AAD Powershell Blocking"
  - If it doesn't exist, create one
- Check if it is being applied to all users
- Check if it is set to blocking

### Additional Improvements
- Logging when IP addresses are added
  - Include a 30 day check to remove IP's after 30 days of no activity


![image](https://github.com/user-attachments/assets/2fc88a32-2c20-44bd-a81d-bee96e8a83a9)

# Registering UnlockEd Application with the Brightspace OAuth2 Authentication Service - Bulk Data Scope Permissions

## Configuration Details for the Brightspace IT Administrator
The following information must be provided to configure UnlockEd within Brightspace:

### https://unlocked.brightspacedemo.com/
* **Application Name:** UnlockEd
* **Redirect URI:** https://staging.unlockedlabs.xyz/api/provider-platforms/callback
* ****Description:**** DescriptionGoesHere
* **Scope:**  
  accommodations:profile:read  
  attributes:schemas:read  
  datahub:dataexports:download,read  
  datasets:bds:read  
  organizations:image:read  
  role:detail:read  
  users:own_profile:read  
  users:own_pronoun:read  
  organizations:organization:read  
  orgunits:course:read  
* **Access Token Lifetime:** 3600 seconds

### Ensure the following options are configured:
✔ Enable refresh tokens

## Navigation Instructions: Registering UnlockEd in Brightspace
To register UnlockEd in Brightspace, follow these steps:

### Administrator Steps:
1. Log into Brightspace.
2. Click on Admin Tools (gear icon in the top navigation bar).
3. Under the Organization Related header, select Manage Extensibility.
4. Navigate to the OAuth 2.0 tab.
5. Click the Register an App button.
6. Use the details provided above to complete the registration form.

### Post-Registration Requirements
Once UnlockEd is registered within Brightspace, UnlockEd developers will need the following values that were generated during the Brightspace registration process:

* **Client ID:**
* **Client Secret:**

Ensure these values are securely shared with the UnlockEd development team.
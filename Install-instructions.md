To be created.

Can use similar structure as [past project](https://github.com/nicmart-dev/linguistnow/wiki/Install-instructions).


To install and run the Feed Me Now application, follow these steps in order listed below:

# Server

## Airtable Database

1. Click on Airtable share link https://airtable.com/appH0gGHCWAg4uegJ/shrc1m5L2rmmZhTWS
  
 Note: It will say "No visible records" which is fine.  

2. (Optional step if you're a collaborator) Click "Use this data". This should create your own empty database with the same schema. 

3. Navigate back to `server` and in the `.env` variable `AIRTABLE_BASE_ID` with the url part that starts with "app"

4. Create a personal access token https://airtable.com/create/tokens

5. In that same `.env` variable, update `AIRTABLE_PERSONAL_ACCESS_TOKEN` with your token id (begins with `pat`)
